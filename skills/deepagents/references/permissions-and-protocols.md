# Permissions and protocols

How to limit what a deep agent may do with its files, and how to put an agent behind an editor,
a frontend or another agent. Covers `FilesystemPermission` rules (matching, allow, deny and
interrupt), how they combine with backends, subagents and human-in-the-loop, what they do
**not** cover, and the three exposure protocols: ACP (editors), AG-UI (frontends) and A2A
(other agents). Backends themselves are in
[backends-and-sandboxes.md](backends-and-sandboxes.md). Sources:
https://docs.langchain.com/oss/python/deepagents/permissions,
https://docs.langchain.com/oss/python/deepagents/backends,
https://docs.langchain.com/oss/python/deepagents/human-in-the-loop,
https://docs.langchain.com/oss/python/deepagents/acp,
https://docs.langchain.com/oss/python/deepagents/ag-ui,
https://docs.langchain.com/oss/python/deepagents/a2a.

## Version gates

| Feature | Needs |
|---|---|
| `permissions=` and `FilesystemPermission` | `deepagents>=0.5.2` |
| `mode="interrupt"` | `deepagents>=0.6.8` |
| File `delete` resolved by first match (an earlier `allow` beats a later `deny`) | `deepagents>=0.7.3` |

## The model

- **Declaration:** pass a list of `FilesystemPermission` rules (`from deepagents import
  FilesystemPermission`) to `create_deep_agent(permissions=[...])`.
- **Enforcement point:** each built-in file tool checks the list **before** calling the
  backend.

| Field | Values | Meaning |
|---|---|---|
| `operations` | `["read"]`, `["write"]` or both | `read` covers `ls`, `read_file`, `glob` and `grep`. `write` covers `write_file`, `edit_file` and `delete` |
| `paths` | Glob list, e.g. `["/workspace/**"]` | `**` matches recursively; `{a,b}` alternates |
| `mode` | `"allow"` (default), `"deny"` or `"interrupt"` | What happens on a match |

**Evaluation rules:**

1. **Order is the order you declare.**
2. **The first rule whose operation and path both match decides.**
3. **No match means allowed.** The default is permissive, so a lockdown needs a final catch-all
   `deny` on `/**`.
4. **Put specific rules before broad ones.** A `/workspace/.env` deny placed after a
   `/workspace/**` allow is never reached.

TS: plain objects, `permissions: [{ operations: ["write"], paths: ["/**"], mode: "deny" }]`.

## What permissions do NOT cover

The most important table here. Rules guard the built-in file tools and nothing else.

| Path to the data | Covered by `permissions`? | Covered by `interrupt_on`? | What to do instead |
|---|---|---|---|
| Built-in file tools (`ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob`, `grep`) | Yes | Yes, if you list the tool | Nothing more |
| Any tool on a **sandbox backend**, `execute` on `LocalShellBackend` | **No.** The docs exclude sandbox backends entirely; a shell can `cat` any path | Yes, if you list the tool | Isolate with a sandbox; HITL on `execute` |
| Your own tools, MCP tools | **No** | Yes, if listed | Validate inside the tool, or use a backend policy hook |
| Interpreter `fs` (`CodeInterpreterMiddleware(fs=True)`) | **No.** It calls the backend directly | **No** | Leave `fs` off, or give it a narrowly scoped backend |
| Interpreter PTC calls (`ptc=[...]`) | Not stated in the docs | **No** (not enforced per call) | Keep the `ptc` allowlist minimal |
| `upload_files()` / `download_files()` from your code | **No.** That is your application, not the agent | Not applicable | Your code is trusted; check what you seed |

**Security warning.** On `FilesystemBackend` with `virtual_mode=False`, or on `LocalShellBackend`,
anything in the "No" rows reaches the real host disk. Path rules are a guardrail for the file
tools, not a security boundary. The boundary is the backend (a sandbox, a `StateBackend`, a
scoped store) plus approval on `execute`.

**Rules or a policy hook?**

| Need | Use |
|---|---|
| Path-based allow or deny on the built-in file tools | `permissions` |
| Audit logging, rate limits, content inspection, or control over custom tools | A backend policy hook: subclass or wrap a backend and return `WriteResult(error=...)` / `EditResult(error=...)` |

## Common rule sets

```python
from deepagents import FilesystemPermission, create_deep_agent

RW = ["read", "write"]

# Read-only agent
read_only = [FilesystemPermission(operations=["write"], paths=["/**"], mode="deny")]

# Confine to /workspace, but keep .env and examples off limits (specific first)
confined = [
    FilesystemPermission(operations=RW, paths=["/workspace/.env", "/workspace/examples/**"], mode="deny"),
    FilesystemPermission(operations=RW, paths=["/workspace/**"], mode="allow"),
    FilesystemPermission(operations=RW, paths=["/**"], mode="deny"),
]

# Deny everything (a base to put narrower allow rules in front of)
deny_all = [FilesystemPermission(operations=RW, paths=["/**"], mode="deny")]

agent = create_deep_agent(model=model, backend=backend, permissions=confined)
```

**Read-only memory:** let the agent read the memory files but not change them. Org-wide policy
files edited only by application code are an example.

```python
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend

agent = create_deep_agent(
    model=model,
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,)),
            "/policies/": StoreBackend(namespace=lambda rt: (rt.context.org_id,)),
        },
    ),
    permissions=[
        FilesystemPermission(operations=["write"], paths=["/memories/**", "/policies/**"], mode="deny"),
    ],
)
```

## Interrupt mode (approval by path)

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model=model,
    permissions=[FilesystemPermission(operations=["write"], paths=["/secrets/**"], mode="interrupt")],
    checkpointer=InMemorySaver(),   # required: a pause needs somewhere to resume from
)
```

- **On a match:** the tool doesn't run. The agent pauses with a HITL interrupt, and a
  reviewer approves, edits or rejects the call.
- **Merged with `interrupt_on`:** interrupt rules join the agent's HITL middleware alongside any
  `interrupt_on` you pass. Resume the same way as any tool interrupt (see the HITL page).
- **Gotcha: anchor the pattern with a literal first segment** (`/secrets/**`,
  `/projects/*/secrets/**`). Bulk calls fire whenever their search subtree *could* overlap the
  rule: `ls`, `glob`, `grep` and `delete` on a directory. An unanchored pattern such as
  `/**/secrets` therefore interrupts far too often.

**Directory deletes are all-or-nothing.** `delete` on a directory checks `write` on the target
and on every descendant. If any of them is denied, nothing is removed. An empty directory gets
the same treatment. A plain file is checked like `write_file` (first match; 0.7.3+).

## How permissions meet HITL

| Mechanism | Granularity | Configure with |
|---|---|---|
| `interrupt_on={"write_file": True, ...}` | Per tool, optionally narrowed by a `when` predicate on the arguments (Python) | `create_deep_agent(interrupt_on=...)`; an `InterruptOnConfig` with `allowed_decisions` |
| `FilesystemPermission(mode="interrupt")` | Per path and operation, on built-in file tools | `permissions=[...]` |

- **Decisions:** Python's default is approve, edit, reject or respond; TypeScript has no
  respond.
- **Use `reject` to refuse a side-effecting call, not `respond`.** The model may read a
  `respond` message as a successful tool result.
- **Sandbox agents:** put `execute` in `interrupt_on`. Path rules can't see inside shell
  commands.

## Subagents

- **Inheritance:** subagents get the parent's rules by default.
- **Override:** a `"permissions"` key in the subagent spec **replaces** the parent's list
  entirely. Nothing merges, so restate every rule the subagent needs.

```python
agent = create_deep_agent(
    model=model,
    backend=backend,
    permissions=confined,
    subagents=[{
        "name": "auditor",
        "description": "Read-only code reviewer",
        "system_prompt": "Review the code for issues.",
        "permissions": [
            FilesystemPermission(operations=["write"], paths=["/**"], mode="deny"),
            FilesystemPermission(operations=["read"], paths=["/workspace/**"], mode="allow"),
            FilesystemPermission(operations=["read"], paths=["/**"], mode="deny"),
        ],
    }],
)
```

**Gotcha: replacing `FilesystemMiddleware` drops your rules.** A `FilesystemMiddleware(...)`
instance of your own (for example one with a `tools=[...]` allowlist) replaces the default. It
does not inherit `backend=` or `permissions=` from `create_deep_agent`, so pass both to it.

## Composite backends with a sandbox default

**The problem:** when the default is a sandbox, a path rule on the default can't be enforced,
because the shell reaches those files anyway.

**The constraint:** every rule must therefore sit under a route prefix. Anything else makes
`create_deep_agent` raise `NotImplementedError`.

```python
composite = CompositeBackend(default=sandbox, routes={"/memories/": memories_backend})

# OK: scoped to a route
create_deep_agent(model=model, backend=composite, permissions=[
    FilesystemPermission(operations=["write"], paths=["/memories/**"], mode="deny"),
])

# NotImplementedError: /workspace/** falls through to the sandbox default
# NotImplementedError: /** spans the routes and the default
```

With a non-sandbox default (`StateBackend`, a store, disk), rules may cover any path.

## Protocols: exposing an agent

| Protocol | Connects the agent to | Package / entry point | Transport |
|---|---|---|---|
| **ACP** (Agent Client Protocol) | Code editors and IDEs | `deepagents-acp`: `AgentServerACP` plus `acp.run_agent` | stdio; the editor launches your script |
| **AG-UI** (Agent User Interaction Protocol) | User-facing frontends | Serve the graph with Agent Server, then wrap it with `LangGraphAgent` from `@ag-ui/langgraph` (TypeScript) | HTTP event stream |
| **A2A** (Agent2Agent) | Other agents | LangSmith Agent Server | Served by the platform |
| MCP (for contrast) | Tools on external servers that **your agent calls** | The LangChain MCP adapters | |

### ACP (editors)

```python
import asyncio
from acp import run_agent
from deepagents import create_deep_agent
from deepagents_acp.server import AgentServerACP
from langgraph.checkpoint.memory import MemorySaver

async def main() -> None:
    agent = create_deep_agent(model=model, system_prompt="You are a helpful coding assistant",
                              checkpointer=MemorySaver())
    await run_agent(AgentServerACP(agent))   # speaks ACP on stdin/stdout

if __name__ == "__main__":
    asyncio.run(main())
```

- **Install:** `pip install deepagents-acp`.
- **Usually launched by the client:** an ACP client (the editor) starts the script and talks to
  it over stdio.
- **Clients:** Zed (an `agent_servers` entry of type `"custom"` with a `command` in
  `settings.json`), JetBrains IDEs, VS Code through `vscode-acp`, and Neovim plugins.
- **Toad** (`toad acp "python path/to/your_server.py" .`) runs one as a local dev tool.
- **A demo coding agent** with a filesystem and shell ships in the repo (`libs/acp`,
  `run_demo_agent.sh`).
- **TS:** `startServer({ agents: {...}, workspaceRoot })` from `deepagents-acp`.
  - **No code needed:** the `npx deepagents-acp` CLI takes `--name`, `--model`, `--workspace`
    and `--skills`.
  - **Registry:** Deep Agents is also listed in the ACP Agent Registry.
- **Security warning:** the quickstart keeps the default state backend, but if you give the
  editor agent `FilesystemBackend` or `LocalShellBackend` (as the demo agent's filesystem and
  shell do), those backends' warnings apply in full. Add rules and HITL before pointing it at a
  real checkout.

### AG-UI (frontends)

1. **Export the graph** from `agent.py`: `agent = create_deep_agent(...)`.
2. **Register it** in `langgraph.json`: `{"graphs": {"deep_agent": "./agent.py:agent"}}`.
3. **Serve it** with `langgraph dev` (`pip install deepagents "langgraph-cli[inmem]"`; listens
   on `http://localhost:2024`).
4. **Wrap it** with the TypeScript adapter. It works the same for Python- and TypeScript-built
   graphs:

```ts
import { LangGraphAgent } from "@ag-ui/langgraph";

const agent = new LangGraphAgent({
  graphId: "deep_agent",                 // key in langgraph.json
  deploymentUrl: "http://localhost:2024",
  emitInterruptOutcome: true,            // structured interrupt outcome on RUN_FINISHED
});
await agent.runAgent({}, { onTextMessageContentEvent({ event }) { process.stdout.write(event.delta); } });
```

- **Events:**

  | Group | Events |
  |---|---|
  | Run | `RUN_STARTED` / `RUN_FINISHED` / `RUN_ERROR` |
  | Steps | `STEP_STARTED` / `STEP_FINISHED` |
  | Text | `TEXT_MESSAGE_START` / `TEXT_MESSAGE_CONTENT` / `TEXT_MESSAGE_END` |
  | Tools | `TOOL_CALL_START` / `TOOL_CALL_ARGS` / `TOOL_CALL_END` / `TOOL_CALL_RESULT` |
  | Reasoning | `REASONING_START` / `REASONING_MESSAGE_CONTENT` / `REASONING_END` |
  | State | `STATE_SNAPSHOT`, then `STATE_DELTA` (JSON Patch). Carries todos, subagent status and custom keys |
  | History | `MESSAGES_SNAPSHOT` |

- **Methods:**
  - `runAgent(parameters?, subscriber?)` runs one call.
  - `subscribe(subscriber)` listens across runs.
  - `abortRun()` cancels.
  - Seed input with `initialMessages`, `addMessage` or `setMessages`.
- **Interrupts:**
  - **Default:** the adapter emits a legacy `on_interrupt` custom event next to `RUN_FINISHED`.
  - **With `emitInterruptOutcome: true`:** `RUN_FINISHED` carries `outcome.type ===
    "interrupt"`.
  - **Resume:** send `resume: [{ interruptId, status: "resolved", payload }]` with the next
    input.
- **Clients:** CopilotKit (which also has a Python FastAPI bridge), OpenBot, or any AG-UI SDK.

### A2A (other agents)

- **No standalone docs page:** the deepagents A2A page only redirects to
  https://docs.langchain.com/langsmith/server-a2a.
- **How to expose:** deploy the agent on LangSmith Agent Server. A custom Agent Server can
  expose it over A2A (or MCP) besides its normal API. Configure the A2A endpoint there; the
  Deep Agents docs give no A2A API of their own.
- **For other agents to call it:** expose it via A2A. **For your agent to call outside tools:**
  use MCP.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
