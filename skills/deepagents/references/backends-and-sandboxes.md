# Backends, sandboxes, interpreters and browsers

Where a deep agent's files live and where its code runs. Covers the built-in filesystem backends
(state, store, local disk, local shell, Context Hub), routing paths between them with
`CompositeBackend`, sandbox backends and their lifecycle, custom backends, the QuickJS code
interpreter, and giving an agent a browser. Path rules and approvals are in
[permissions-and-protocols.md](permissions-and-protocols.md). Sources:
https://docs.langchain.com/oss/python/deepagents/backends,
https://docs.langchain.com/oss/python/deepagents/sandboxes,
https://docs.langchain.com/oss/python/deepagents/interpreters,
https://docs.langchain.com/oss/python/deepagents/browser-use.

## The model

- **One backend serves every built-in file tool** (`ls`, `read_file`, `write_file`,
  `edit_file`, `delete`, `glob`, `grep`): `create_deep_agent(..., backend=...)`. None given
  means `StateBackend()`. `read_file` returns images (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`)
  as multimodal blocks on every backend.
- **`execute` exists only if the backend implements `SandboxBackendProtocol`** (sandboxes,
  `LocalShellBackend`); it is checked on every model call and hidden otherwise. Likewise
  `delete` is hidden when a custom backend can't delete.
- **Pass instances, not factories.** `backend=lambda rt: StateBackend(rt)` is deprecated since
  0.5.0 (still runs, with a warning); backends now find the runtime themselves.

## Which backend when

**Rule:** keep `StateBackend` as the default, route only the paths that must outlive a thread
or touch real files to another backend, and give anything that runs code a sandbox, never the
host.

| Backend (`deepagents.backends`) | Data lives | Scope | `execute` | Use when |
|---|---|---|---|---|
| `StateBackend()` (default) | LangGraph state, saved by the checkpointer | One thread | No | Scratch files and evicted large tool results. Safe anywhere |
| `StoreBackend(namespace=...)` | A LangGraph `BaseStore` | Across threads | No | Memories and instructions that must survive the thread. You already run a store, or deploy on Agent Server, which provides one |
| `ContextHubBackend("owner/name")` | A LangSmith Context Hub repo, one commit per write | Across threads | No | Durable files with commit history, without wiring a `BaseStore`. Needs `LANGSMITH_API_KEY` |
| `FilesystemBackend(root_dir=..., virtual_mode=True)` | Real disk under `root_dir` | Host | No | Local CLIs, coding tools, CI, mounted volumes. **Not** web servers or APIs |
| `LocalShellBackend(root_dir=..., env=...)` | Real disk, plus a shell on the host | Host | Yes | Your own dev machine, with an agent you trust. **Never** in production or with untrusted input |
| A sandbox (`LangSmithSandbox`, `DaytonaSandbox`, `E2BSandbox`, ...) | A remote, isolated machine | Whatever you choose (see Lifecycle) | Yes | Anything that runs code, installs packages or runs tests, especially when deployed |
| `CompositeBackend(default=..., routes={...})` | Delegates by path prefix | Mixed | Only if the default or route supports it | Combining the above in one filesystem tree |

`FilesystemBackend` and `LocalShellBackend` reach the host: keep them out of deployed agents.

## StateBackend

```python
from deepagents import create_deep_agent
from deepagents.backends import StateBackend

agent = create_deep_agent(model=model)                          # same as:
agent = create_deep_agent(model=model, backend=StateBackend())
```

- **Persistence:** files persist across turns on the same thread through checkpoints. Other
  threads never see them.
- **Subagents:** the supervisor and its subagents share it. Files a subagent writes stay after
  it finishes.
- **Gotcha:** `StateBackend.upload_files()` must run inside a graph run (a node or a tool).
  Called outside one, it raises `RuntimeError`.

## StoreBackend and namespaces

```python
from deepagents import create_deep_agent
from deepagents.backends import StoreBackend
from langgraph.store.memory import InMemoryStore

agent = create_deep_agent(
    model=model,
    backend=StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,)),
    store=InMemoryStore(),   # local dev only; leave out on LangSmith Agent Server
)
```

- **The store goes on `create_deep_agent(store=...)`,** not on the backend.
- **`namespace` is a factory**, `Callable[[Runtime], tuple[str, ...]]` (`langgraph.runtime`),
  that decides whose data a call touches. It can read `rt.context` (your context schema, e.g.
  `rt.context.org_id`), `rt.server_info` (Agent Server: assistant ID, graph ID, authenticated
  user) and `rt.execution_info` (thread, run and checkpoint IDs).

| Scope | Namespace |
|---|---|
| Per user | `lambda rt: (rt.server_info.user.identity,)` |
| Per assistant (all users share) | `lambda rt: (rt.server_info.assistant_id,)` |
| Per conversation | `lambda rt: (rt.execution_info.thread_id,)` |
| Per user and conversation | Combine them in one tuple; add a suffix such as `"filesystem"` to keep namespaces apart |

**Gotchas:**

- **Always set `namespace` for multi-user apps.** Without it, the legacy fallback keys storage
  on `assistant_id`, so all users of an assistant share files. (Inferred, by analogy with the
  browser page: derive user keys from authenticated identity.)
- **Allowed characters:** letters, digits, `-`, `_`, `.`, `@`, `+`, `:`, `~`; wildcards
  (`*`, `?`) are rejected.
- **0.5.2 changed the factory argument** from a `BackendContext` wrapper to the `Runtime`
  (`rt.server_info` / `rt.execution_info` need 0.5.0+). The old `.runtime` / `.state` accessors
  warn and, per the docs, go in 0.7. Nothing replaces `ctx.state`: namespaces must not depend
  on mutable state.

## ContextHubBackend

`ContextHubBackend("my-agent")` (or `"owner/name"`; the docs show only a Python sample) mounts a
LangSmith Context Hub agent repo at `/`, linked skill repos under `/skills/`. The tree is pulled
lazily, then cached in memory. Each write or edit is a Hub commit on the last known parent: if
someone else pushed first, it fails (pull again, retry). A missing repo reads as empty; the
first write creates it. `upload_files()` takes UTF-8 text only (`invalid_path` otherwise).

## FilesystemBackend (local disk)

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, FilesystemBackend, StateBackend

agent = create_deep_agent(
    model=model,
    backend=CompositeBackend(
        default=StateBackend(),
        routes={"/workspace/": FilesystemBackend(root_dir="/abs/path/to/project", virtual_mode=True)},
    ),
)
```

`root_dir` must be absolute. Paths are resolved safely, unsafe symlink traversal is avoided
where possible, and `grep` may use ripgrep.

**Security: what it hands the agent.**

| Risk | Detail |
|---|---|
| Reads every file the process can read | `.env` files, API keys and credentials included |
| Exfiltration | Combined with any network tool, those secrets can leave the machine |
| Writes are real | No undo |
| `virtual_mode=False` is the default | With it, `root_dir` restricts **nothing**. Always pass `virtual_mode=True`, which blocks `..`, `~` and absolute paths outside the root |

Safeguards: approve risky calls (`interrupt_on` or permission rules), keep secrets off
reachable paths (especially in CI), and use a sandbox once deployed.

**Gotcha: internal files land on disk.** The harness writes its own data through the default
backend: evicted tool output under `/large_tool_results/` and conversation history under
`/conversation_history/`. With `FilesystemBackend` as the only backend, those files appear in
your project. Use the composite above: real disk under a route, `StateBackend` as the default.
That composite also fits a mounted volume (for example a `ReadWriteMany` PVC); keep package
installs off shared network filesystems.

## LocalShellBackend (host shell)

```python
from deepagents.backends import LocalShellBackend

backend = LocalShellBackend(root_dir=".", env={"PATH": "/usr/bin:/bin"})
```

- **What it is:** `FilesystemBackend` plus `execute`, run with `subprocess.run(shell=True)` on
  the host, unsandboxed. Commands start in `root_dir` but can touch any path.
- **Options:** `timeout` (120 s per command), `max_output_bytes` (100,000), and the
  environment options `env` and `inherit_env`.

**Security warning.** The agent runs arbitrary commands as your user: it can read every secret
you can, change or delete anything with no undo, and use unlimited CPU, memory and disk.
**`virtual_mode=True` protects nothing once a shell exists.** The documented sample still passes
it, but it only constrains the file tools. Put HITL approval on `execute` (strongly
recommended); use it only on a personal dev machine or in CI with managed secrets; never on
shared or production systems or with untrusted input.

TS: `new LocalShellBackend({ workingDirectory: "." })`. Other TypeScript constructors take an
options object: `new FilesystemBackend({ rootDir, virtualMode })`.

## CompositeBackend (routing)

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.store.memory import InMemoryStore

agent = create_deep_agent(
    model=model,
    backend=CompositeBackend(
        default=StateBackend(),
        routes={"/memories/": StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,))},
    ),
    store=InMemoryStore(),   # the store is passed to the agent, not the backend
)
```

- **Routing is by path prefix; the longest wins** (`"/memories/projects/"` beats
  `"/memories/"`). `ls`, `glob` and `grep` merge results and keep the original prefixes.
- **A `StoreBackend` route needs a store** (`store=`, or the platform's).
- **Internal data (evicted results, history) goes to the default.** Keep it `StateBackend`
  unless you want those files persisted.
- **With a sandbox as the default,** every permission rule must sit under a route. TS:
  `new CompositeBackend(new StateBackend(), { "/memories/": new StoreBackend({...}) })`.

## Offloading binary content

Keeps base64 media out of checkpoints; off by default. Pass your own
`FilesystemMiddleware(backend=backend, offload_binary_content=True)` (`from deepagents.middleware
import FilesystemMiddleware`) in `middleware=`, on the agent's own backend. It scans inline
base64 and `data:` URLs in human messages and every tool result, stores them at
`/blobs/<sha256>` (or under `artifacts_root`), keeps references in history and restores the
media before each model call.

- **Gotcha: no effect when blobs route to `StateBackend`** (also via a composite). Route the
  blob path to a backend outside graph state, such as a sandbox or `FilesystemBackend`.
- **Gotcha:** earlier checkpoints keep the original payload; keep blob storage available when
  resuming. An override replaces the default middleware, so pass it `backend` (and any
  `permissions`) yourself.

## Custom backends and policy hooks

Subclass `BackendProtocol` (`deepagents.backends.protocol`):

| Method | Returns | Notes |
|---|---|---|
| `ls(path)` | `LsResult` | `FileInfo` entries: `path`, plus `is_dir`, `size` and `modified_at` when known. Sort by path |
| `read(file_path, offset=0, limit=2000)` | `ReadResult` | `file_data` is a `FileData` (`content`, `encoding` of `"utf-8"` or `"base64"`, timestamps) |
| `write(file_path, content)` | `WriteResult` | The docs disagree: the methods table says create or overwrite, the protocol reference says create-only with an error on conflict. Check against your version |
| `edit(file_path, old_string, new_string, replace_all=False)` | `EditResult` | `old_string` must be unique unless `replace_all`. Report `occurrences` |
| `glob(pattern, path=None)` | `GlobResult` | `FileInfo` matches; an empty list if none |
| `grep(pattern, path=None, glob=None)` | `GrepResult` | A literal string search. Matches are `GrepMatch` (`path`, `line`, `text`) |
| `delete(file_path)` | `DeleteResult` | Optional; removes directories recursively |

- **Never raise.** Put failures in the result's `error` field, e.g.
  `ReadResult(error="Error: File '/x' not found")`.
- **`files_update`:** the protocol reference still says state backends set it; the migration
  table lists it as deprecated (backends write state themselves). Leave it `None`.
- **For `execute`,** implement `SandboxBackendProtocol`, which adds that one method.
- **Policy hooks** (audit logs, rate limits, content checks): subclass a backend
  (`class GuardedBackend(FilesystemBackend)` overriding `write` and `edit`) or wrap one in a
  delegating `BackendProtocol`; refuse with `WriteResult(error=...)` / `EditResult(error=...)`.
- TS: backends implement `AnyBackendProtocol` (`BackendProtocolV1` or `BackendProtocolV2`).

## Sandboxes

A sandbox is a backend that runs on an isolated remote machine: every file tool plus `execute`.

How it works: a provider implements only `execute()`; `BaseSandbox` builds every file
operation as a script run through it. `execute` returns combined stdout/stderr then a line such
as `[Command failed with exit code 127]`; huge output is saved to a file for the agent to page
through with `read_file`. Your code can call it too: `backend.execute("python --version").output`.

**Providers** (one integration package each):

| Provider | Package | Backend class |
|---|---|---|
| LangSmith (first-party, managed) | `langsmith` | `LangSmithSandbox` (`deepagents.backends.langsmith`; one sample imports it from `deepagents.backends`) |
| AWS AgentCore | `langchain-agentcore-codeinterpreter` | `AgentCoreSandbox(interpreter=...)` |
| Databricks | `databricks-langchain[deepagents]>=0.22.0` | `DatabricksSandbox(client, "sandboxes/<name>")` |
| Daytona | `langchain-daytona` | `DaytonaSandbox(sandbox=...)` |
| E2B | `langchain-e2b` | `E2BSandbox(sandbox=...)` |
| Modal | (import `langchain_modal`) | `ModalSandbox(sandbox=...)` |
| NVIDIA OpenShell | `langchain-nvidia-openshell` | `OpenShellSandbox(sandbox=...)` |
| Runloop | `langchain-runloop` | `RunloopSandbox(devbox=...)` |
| Vercel | `langchain-vercel-sandbox` | `VercelSandbox(sandbox=...)` |

You create the machine with the provider's SDK, wrap it, and tear it down yourself:

```python
from deepagents import create_deep_agent
from deepagents.backends.langsmith import LangSmithSandbox
from langsmith.sandbox import SandboxClient

client = SandboxClient()
ls_sandbox = client.create_sandbox()
backend = LangSmithSandbox(sandbox=ls_sandbox)
try:
    backend.upload_files([("/src/index.py", b"print('Hello')\n")])   # seed: absolute paths, bytes
    agent = create_deep_agent(model=model, backend=backend)
    agent.invoke({"messages": [{"role": "user", "content": "Run /src/index.py"}]})
    for r in backend.download_files(["/output.txt"]):                # collect artifacts
        print(r.path, r.content.decode() if r.content is not None else r.error)
finally:
    client.delete_sandbox(ls_sandbox.name)                            # sandboxes bill until deleted
```

Two ways files cross: the agent's tools go through `execute()` inside the sandbox; your code
uses `upload_files()` / `download_files()`, which use the provider's transfer API, to seed inputs
and collect outputs. **Deleting a sandbox deletes its files**: download artifacts first.

### Lifecycle

| Scope | Key | Behaviour | Fits |
|---|---|---|---|
| Thread-scoped (default, most common) | `config["configurable"]["thread_id"]` | One sandbox per conversation, reused on later turns, removed by TTL | Analysis bots that start clean each time |
| Assistant-scoped | `config["configurable"]["assistant_id"]` | One sandbox for every thread; files, packages and clones persist | A coding assistant that keeps a cloned repo |

- **Resolve the sandbox in an async graph factory**: `async def agent(config: RunnableConfig)`
  reads the key, finds the sandbox named after it (`client.list_sandboxes()`) or creates one,
  and returns `create_deep_agent(..., backend=LangSmithSandbox(sandbox=...))`. Factories get no
  full `Runtime` (no `server_info` / `execution_info`), hence `config["configurable"]`.
- **Set an idle TTL** (`client.create_sandbox(name=..., idle_ttl_seconds=3600)`) so abandoned
  sandboxes stop billing. Assistant scope grows forever without a TTL, snapshot resets or cleanup.

### Where the agent runs

| Pattern | Pros | Cons |
|---|---|---|
| **Sandbox as tool** (agent on your server, calls the provider API; used in every sample) | Change agent code without rebuilding images; API keys stay outside; a sandbox crash loses no agent state; parallel sandboxes; pay for execution only | Network latency on each call |
| **Agent in sandbox** (image with `deepagents-code`, you talk to it over the network) | Close to local development | API keys must live inside; rebuild the image on every change; you build the HTTP or WebSocket layer |

### Sandbox security

A sandbox protects your **host**. It does not protect what is **inside** it.

| Risk | What it means | Mitigation |
|---|---|---|
| Prompt (context) injection | Whoever controls part of the input can make the agent run any command in the sandbox | Treat sandbox output as untrusted; review it before acting on it |
| Exfiltration | With network access, data can leave over HTTP or DNS | Block the network when not needed (some providers can, e.g. Modal) |
| Secrets in the sandbox | Env vars, mounted files and provider `secrets` options can all be read and sent out, even short-lived ones | **Never put secrets in a sandbox** |

**Calling authenticated APIs:** best, make the call a tool that runs on your host, outside the
sandbox, so the agent never sees the credential; or use a provider proxy that adds credentials
to outgoing requests (few offer one). If you must inject a secret anyway (unsafe, and still
bypassable), add HITL on **every** tool, restrict the network, use the narrowest scope and
shortest lifetime, and watch outbound traffic.

**Permissions don't constrain sandbox backends.** Path rules can't stop `cat` in a shell; see
the permissions file.

## Code interpreters (QuickJS)

An interpreter is an in-process JavaScript workspace inside the agent loop: loops, branching,
retries and data shaping, without a model turn per step. Only the final value returns to the
model. Requires Python 3.11+ and `langchain-quickjs>=0.3.0`; install with
`pip install -U "deepagents[quickjs]"`. TS: `createCodeInterpreterMiddleware({ ptc: [...] })`
from `@langchain/quickjs`.

```python
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model=model,
    middleware=[CodeInterpreterMiddleware(ptc=["web_search"], mode="thread")],
)
```

- **What it adds:** an `eval` tool that runs JavaScript in QuickJS (compiled to WebAssembly, on
  wasmtime).
- **What eval returns:** the last expression's value, plus the captured `console.log`, `warn`
  and `error` output.
- **No outside access by default:** no files, network, shell, packages or clock. Each opening
  is an explicit bridge:
  - **`ptc=[...]`** (programmatic tool calling): an allowlist of tool names or `BaseTool`
    objects, exposed as async camelCase functions. `web_search` becomes
    `await tools.webSearch({query: ...})`. Off by default.
  - **`task()`:** dispatches configured subagents from code (dynamic subagents), for example
    `task({description, subagentType})` inside `Promise.all`. On when the agent has subagents;
    `subagents=False` turns it off.
  - **`fs=True`** (`langchain-quickjs>=0.4.0`): an `fs` object, shaped like Node's, over the agent's
    backend.
    - **Functions:** `readFile`, `writeFile`, `readdir`, `access` and `rm`.
    - **Limits:** async and UTF-8 only. `stat`, `glob`, `mkdir` and sync calls throw
      `ERR_METHOD_NOT_IMPLEMENTED`.
    - **Other factories:** with an agent factory other than `create_deep_agent`, pass `fs=backend`.
      Use one middleware per backend.

| Need | Use |
|---|---|
| One or two external calls | Plain tool calling |
| In-memory loops and transforms | Interpreter |
| Many tool calls orchestrated from code | Interpreter with `ptc` |
| Fan-out over many items, verification, recursion | Interpreter with `task()` (dynamic subagents) |
| Shell, packages, tests, OS files | A sandbox |

**Options** (defaults): `memory_limit` (64 MB), `timeout` (5.0 s per `eval`), `tool_name`
(`"eval"`), `capture_console` (`True`), `max_result_chars` (40000), `max_ptc_calls` (256 per
`eval`), `max_snapshot_bytes` (`memory_limit`), `mode` (`"thread"`). Modes: `"thread"` snapshots
state into graph state after each turn and reloads it when the following turn starts (no checkpointer needed;
add one for durable threads or time travel); `"turn"` keeps state within one turn; `"call"` is
a fresh REPL per `eval`.

**Gotchas:** snapshots keep only serializable data (functions and classes throw "not restored
because it is not serializable" afterwards), and restoring one doesn't undo tool side effects.

**Security:**

- **Approvals and permissions don't apply** to `ptc` calls (`interrupt_on` isn't enforced per
  call) or to `fs`, which calls the backend directly. On `FilesystemBackend` with
  `virtual_mode=False`, or a local shell backend, `fs` means the host disk. Leave `fs` off for
  agents that depend on rules or approvals.
- **The `ptc` allowlist is a permission boundary.** Don't bridge tools that spend money, change
  data or reach an open network unless you mean to.
- **QuickJS is not a production sandbox.** A wasmtime bug is the escape path: keep wasmtime
  updated, and isolate workers in processes or containers for hostile multi-tenant load.

## Browser use

An agent needs a browser and browser tools.

**Browsers:**

| Browser | Notes |
|---|---|
| Local Chrome or Chromium (your machine or a sandbox) | Can open its own `localhost`; no provider signup, but Chrome upkeep is yours |
| Remote (e.g. Browserbase) | Isolated from you; needs an API key. **Can't reach your `localhost` or your sandbox's** |

**Tools:**

| Toolset | How it attaches |
|---|---|
| Stagehand v4 (recommended) | `StagehandMiddleware(stagehand=...)` from `langchain-stagehand` (Python 3.11+, LangChain 1.4.7+, Stagehand 4.3.0+) |
| Playwright MCP | An MCP adapter running `npx @playwright/mcp@latest`. `PLAYWRIGHT_MCP_CDP_ENDPOINT` attaches it to a running browser; keep that value out of prompts and Git |
| agent-browser CLI | Install it in a sandbox; the agent drives it through `execute` |

Stagehand's tools, over one persistent browser: `snapshot` (accessibility tree with element
IDs, valid only until the next snapshot), `run` (batched `click`, `hover`, `fill`, `type`,
`press`, `select`, or Playwright-style JavaScript) and `screenshot`.

```python
import asyncio, os
from deepagents import create_deep_agent
from langchain_stagehand import StagehandMiddleware
from stagehand import Stagehand, browserbase

async def main():
    browser = await browserbase.launch(api_key=os.environ["BROWSERBASE_API_KEY"])
    try:
        stagehand = await Stagehand.create(browser=browser)
        agent = create_deep_agent(model=model, middleware=[StagehandMiddleware(stagehand=stagehand)])
        await agent.ainvoke({"messages": [{"role": "user", "content": "..."}]})
    finally:
        await browser.close()

asyncio.run(main())
```

- **The browser tools are async:** use `ainvoke` or `astream`. You own the browser: close it,
  or leave it running between runs so tabs and sign-ins carry over. Give the tools to a subagent to keep
  long snapshots out of the main agent's context.
- **Scope is yours to choose** (the middleware passes whatever client you give it): one browser
  per thread, or per verified user to reuse logins. Never share a signed-in browser between
  unrelated users; give concurrent runs separate clients. Browser state isn't checkpointed.

**End-to-end QA in a sandbox:** build a LangSmith sandbox snapshot holding the app and
`agent-browser install --with-deps`. Your code starts the app (`sandbox.run(...)`), waits on it
with `curl` through `backend.execute`, and opens it with
`agent-browser --session qa --args "--no-sandbox" open http://127.0.0.1:3000`; the agent then
tests through `execute`. `--no-sandbox` is only for root-run images, where the disposable
sandbox is the isolation. Download screenshots with `download_files()` before deleting the
sandbox, and assert results independently rather than trusting the agent's report.

**Security:**

- **Session reach:** code in the browser acts as every account logged in there.
- **Use** throwaway accounts and dummy cards, and require HITL before any purchase.
- **Treat page text as untrusted input.**
- **Keep credentials out of prompts and tool inputs.**
- **Isolate untrusted tasks:** Stagehand's `run` executes model-written JavaScript, so use
  Browserbase (or the sandbox) as the boundary.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
