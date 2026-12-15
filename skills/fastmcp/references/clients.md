# Clients: connecting, calling, answering the server

How to use `fastmcp.Client` against any MCP server: picking the transport, the connection
lifecycle and protocol era, calling tools and reading resources and prompts, the callbacks a
client registers to answer server requests (sampling, elicitation, roots) and to receive
notifications (logs, progress, list changes), background tasks, `ClientGroup`, the
client-only `fastmcp-slim` package and the `fastmcp-remote` stdio bridge. Client
authentication (OAuth, bearer tokens, client credentials) is in auth.md.

Sources: https://gofastmcp.com/clients/client, https://gofastmcp.com/clients/transports,
https://gofastmcp.com/clients/client-groups, https://gofastmcp.com/clients/client-only-package,
https://gofastmcp.com/clients/fastmcp-remote, https://gofastmcp.com/clients/tools,
https://gofastmcp.com/clients/resources, https://gofastmcp.com/clients/prompts,
https://gofastmcp.com/clients/roots, https://gofastmcp.com/clients/sampling,
https://gofastmcp.com/clients/elicitation, https://gofastmcp.com/clients/logging,
https://gofastmcp.com/clients/progress, https://gofastmcp.com/clients/notifications,
https://gofastmcp.com/clients/tasks

## The basics

- Every operation happens inside `async with client:`. Entering connects and negotiates;
  leaving disconnects. Contexts are reference counted, so nesting or re-entering the same
  client reuses the open connection.
- asyncio only. trio and other backends are not supported.
- One `Client` class serves scripts, agent loops and tests. Your code decides which
  operations run; the client only discovers and executes them.

```python
import asyncio
from fastmcp import Client, FastMCP

mcp = FastMCP("Inventory")

@mcp.tool
def stock_count(sku: str) -> int:
    return {"WIDGET": 12}.get(sku, 0)

async def main():
    async with Client(mcp) as client:          # in-memory, no network
        result = await client.call_tool("stock_count", {"sku": "WIDGET"})
        print(result.data)                     # 12

asyncio.run(main())
```

## What the first argument becomes

`Client(source)` runs transport inference. The rules, as implemented in
`fastmcp.client.transports.inference`:

| You pass | Transport | Notes |
|---|---|---|
| a `ClientTransport` instance | used as is | the only way to set env, cwd, headers, SSE limits |
| a `FastMCP` server object (or the SDK's server) | `FastMCPTransport` (in-memory) | same process, same env vars and memory; full package only |
| `Path("x.py")` | `PythonStdioTransport` | launches a subprocess |
| `Path("x.js")` | `NodeStdioTransport` | any other suffix raises `ValueError` |
| a string naming an existing `.py`/`.js` file | stdio, with a deprecation warning | in FastMCP 5 a string will only mean a URL; pass a `Path` |
| an `http(s)` URL | `StreamableHttpTransport` | `SSETransport` if the URL ends in `/sse` |
| an `mcpServers` dict or `MCPConfig` | `MCPConfigTransport` | one server: direct, no prefix; several: prefixed by server name |

Inference trusts its input: a string path starts a process and a config dict can run any
command. If server locations come from users, validate them and build the transport
yourself (e.g. `StreamableHttpTransport(url=...)`) rather than handing the raw value to
`Client`.

## Transports in detail

**Stdio** (`StdioTransport(command=, args=, env=, cwd=, keep_alive=)`, or the
`PythonStdioTransport`/`NodeStdioTransport` shortcuts):

- The child gets only an allowlist of environment variables (POSIX: `HOME`, `LOGNAME`,
  `PATH`, `SHELL`, `TERM`, `USER`; Windows has its own list). API keys in your shell do
  **not** reach the server. Put what it needs in `env=`, which is merged over the allowlist.
- `keep_alive=True` (default) reuses one subprocess across successive `async with` blocks
  on the same transport. A different `Client(timeout=...)` restarts an idle subprocess;
  concurrent clients share it and its timeout (with a warning). The subprocess ends when the
  last connected client leaves.
- A kept-alive session belongs to the event loop that started it. Another loop gets a fresh
  subprocess; two loops holding overlapping sessions on one transport raise. Use one
  transport per loop.
- With an inferred `Path`, pass `Client(Path("s.py"), keep_alive=False)`. Passing
  `keep_alive` with HTTP, SSE, in-memory or config transports raises `ValueError`.

**Streamable HTTP** (`StreamableHttpTransport(url, headers=, auth=, verify=,
httpx_client_factory=, max_sse_event_size=)`), the production choice:

- Incoming SSE events are capped at 1 MiB. Large tool results or resources need an explicit
  transport with a bigger `max_sse_event_size` (or `None`); a bare URL keeps the default.
- `verify=` on `Client` or the transport takes `False`, a CA bundle path or an
  `ssl.SSLContext`. Verification uses the OS trust store via httpx2, so updating certifi
  alone does not change what is trusted.
- `httpx_client_factory(**kwargs)` is for proxies, mTLS, event hooks. If the `Client` has no
  timeout, the factory owns it: `kwargs.setdefault("timeout", httpx2.Timeout(30.0,
  read=None))`. Never set a read timeout there; an httpx `ReadTimeout` tears down the whole
  MCP session. Request deadlines belong to `Client(timeout=)` or per-call `timeout=`.

**SSE** (`SSETransport`): kept for old servers only, and always negotiates the legacy era.

**In-memory**: pass the server object. The standard way to test a server: no port, no
subprocess, assertions on `result.data`.

## Configuration dicts and multi-server clients

```python
config = {"mcpServers": {
    "weather": {"url": "https://weather.example.com/mcp", "timeout": 5000},
    "assistant": {"command": "python", "args": ["./assistant.py"], "env": {"LOG_LEVEL": "INFO"}},
}}
async with Client(config, timeout=30) as client:
    await client.call_tool("weather_get_forecast", {"city": "London"})
    await client.read_resource("weather://weather/icons/sunny")
```

| With several servers | Becomes |
|---|---|
| tool `get_forecast` on `weather` | `weather_get_forecast` |
| prompt `p` on `weather` | `weather_p` |
| resource `weather://icons/sunny` | `weather://weather/icons/sunny` (name inserted after the scheme) |

- Entry `timeout` is in **milliseconds**; `Client(timeout=)` is in **seconds**. An entry
  value wins for that backend, `0` disables it, and the client timeout still bounds the whole
  routed request.
- Per-entry `tools` transforms rename, re-describe or hide/default arguments (keyed by the
  server's own tool name, before prefixing). `include_tags`/`exclude_tags` filter; an empty
  `include_tags` list includes nothing.
- A multi-server config is one aggregate endpoint: every backend shares the outer client's
  era, handlers and policy. If any backend needs legacy, all legs reconnect as legacy. For
  independent connections, use `ClientGroup` (below).

## Lifecycle and protocol era

FastMCP 4 speaks two eras: **legacy** (the `initialize` handshake, with a standing
back-channel) and **modern** (`2026-07-28`, discovered via `server/discover`, sessionless).

| `mode=` | Behaviour |
|---|---|
| `"auto"` (default since 4.0) | probe discovery, go modern if the server proves it, else legacy |
| `"legacy"` | force the handshake; the 3.x behaviour |
| `"2026-07-28"` | adopt that modern version directly, no probe; `server_info.name` is empty and `instructions` is `None` |

What depends on the era:

| Feature | Legacy | Modern |
|---|---|---|
| `client.ping()`, `transport.get_session_id()`, `client.initialize()` | yes | raises |
| server pushes sampling/elicitation/roots mid-call | yes | no; answered as input-required rounds instead |
| background tasks | never (tools run synchronously) | yes, with `fastmcp_tasks` |
| `client.listen(...)` change streams | raises `ListenNotSupportedError` | yes |
| response cache, client extensions, result claims | inert | yes |
| SSE transport | always | never |

After connecting, `client.protocol_version`, `server_info`, `server_capabilities` and
`instructions` are filled from either era's result and reset to `None` on disconnect. For
manual control use `Client(..., auto_initialize=False, mode="legacy")` then
`await client.initialize(timeout=10.0)`; `is_connected()` and `initialize_result` report
state. Identify your application with `client_info=Implementation(name=..., version=...)`
(from `mcp.types`); the default identity is `fastmcp` and the installed version.

Other constructor knobs worth knowing: `timeout` (default request deadline), `init_timeout`,
`auth` (see auth.md), `input_required_max_rounds` (default 10), `cache`, `extensions`.

## Tools

```python
tools = await client.list_tools()          # all pages; each has name, description, input_schema
page = await client.list_tools_mcp(cursor=None)   # one raw page; follow page.next_cursor
result = await client.call_tool("add", {"a": 5, "b": 3}, timeout=2.0)
```

`call_tool(name, arguments=None, *, version=, timeout=, progress_handler=,
raise_on_error=True, meta=)` returns FastMCP's `CallToolResult`:

| Field | Holds |
|---|---|
| `.data` | Python objects rebuilt from the output schema: datetimes, UUIDs, models, extra fields; primitives unwrapped from `{"result": ...}` |
| `.content` | MCP content blocks (text, image, audio, ...) |
| `.structured_content` | the raw JSON the server sent |
| `.is_error` | tool reported failure |
| `.meta` | the result's `_meta` |

- `.data` is `None` when there is no structured content or it fails to deserialize; fall
  back to `.content`. Structured content with no output schema comes back as a dict.
- A failing tool raises `fastmcp.exceptions.ToolError`. `raise_on_error=False` returns the
  result with `is_error=True` instead.
- **A timeout is not a `ToolError`.** It raises `mcp.MCPError` with code
  `mcp_types.REQUEST_TIMEOUT` (-32001). Catch it, check `exc.code`, re-raise anything else.
  Per-call `timeout` overrides the client's.
- `meta={...}` sends request metadata the server can read (tracing ids, caller info).
- `version="1.0"` picks a specific version; the default is the highest.
- `call_tool_mcp()` returns the raw protocol result, no hydration, no raising.

Agent loop pattern: `list_tools()` → convert each `input_schema` to your model SDK's tool
format → when the model asks, `call_tool(name, args)` → return the result. Your code decides
which tools the model may call.

## Resources and prompts

```python
items = await client.read_resource("weather://london/current")   # templates: fill the URI
for item in items:
    if isinstance(item, BlobResourceContents):                  # from mcp_types
        data = base64.b64decode(item.blob)                      # blob is a base64 str
    else:
        print(item.text, item.mime_type)
```

- `read_resource` returns a list of text or blob contents. Blobs are base64 **strings**;
  decode before writing bytes.
- `list_resources()`, `list_resource_templates()`, `read_resource(uri, version=)`;
  `read_resource_mcp()` for the raw `ReadResourceResult`.
- `get_prompt(name, arguments, version=)` returns a `GetPromptResult` whose `messages` have
  role `user` or `assistant` (MCP prompts have no system role).
- Prompt arguments may be any object: the client JSON-encodes non-strings with
  `pydantic_core.to_json()` (the protocol requires string arguments) and FastMCP servers
  decode them back. `get_prompt_mcp()` gives the raw result.
- The list methods accept `cache_mode=` when a response cache is configured.

## Response cache and extensions

- `cache=True` turns on an in-memory cache for `list_tools`/`list_resources`/
  `list_prompts`, honouring the server's `ttlMs` and `cacheScope` hints. Off by default and
  inert on legacy connections.
- `cache=CacheConfig(...)` (from `mcp.client.caching`) sets TTL, store, partition. A custom
  `store` needs a `target_id`. For a fleet-wide cache use
  `fastmcp.client.caching.KeyValueResponseCacheStore(storage=<AsyncKeyValue backend>)`;
  shared stores require a `partition` derived from a **verified** credential, and a new
  client when the principal changes. `share_public=True` lets server-marked public results
  cross partitions.
- Per call: `cache_mode="use" | "refresh" | "bypass"`.
- `extensions=[...]` takes `ClientExtension` objects (capability advert, result claims,
  notification bindings), modern-only. `SkillsClientExtension()` from `fastmcp.skills` adds
  `list_skills()`, `list_skills_mcp()`, `get_skill(uri)`, `get_skill_mcp()`; they raise
  before sending if you didn't opt in or the server lacks `io.modelcontextprotocol/skills`.

## Handlers the client supplies

All are constructor arguments. Sampling, elicitation and roots are **requests** from the
server; one registration answers both eras (pushed on legacy, input-required round on
modern, where the client re-issues the call with the answer, up to
`input_required_max_rounds`).

| Parameter | Answers | Signature / value |
|---|---|---|
| `sampling_handler` | server wants an LLM completion | `async (messages, params, context) -> str \| CreateMessageResult` |
| `sampling_capabilities` | advertises tool-use in sampling | `SamplingCapability(tools=SamplingToolsCapability())` |
| `elicitation_handler` | server wants user input | `async (message, response_type, params, context) -> data \| ElicitResult` |
| `roots` | server asks which paths it may use | list of `file://` URIs, or `async (context) -> list[str]` |
| `log_handler` | server log notifications | `async (LogMessage) -> None` |
| `progress_handler` | progress notifications | `async (progress, total, message) -> None`; also per call |
| `message_handler` | all notifications and transport errors | function or `MessageHandler` subclass |

### Sampling

The server borrows your model: you choose it and pay for it. Return a string and FastMCP
wraps it; return `CreateMessageResult` to report the real model or non-text content. A raised
exception goes back to the server as an error. `params` (`SamplingParams`) carries
`system_prompt`, `model_preferences`, `temperature`, `max_tokens`, `stop_sequences`, `tools`,
`tool_choice`; honouring them is up to you.

Built-in handlers (each needs its extra):

| Handler | Import | Extra |
|---|---|---|
| `OpenAISamplingHandler(default_model=, client=)` | `fastmcp.client.sampling.handlers.openai` | `fastmcp[openai]`; `client=AsyncOpenAI(base_url=...)` for compatible servers |
| `AnthropicSamplingHandler(default_model=)` | `fastmcp.client.sampling.handlers.anthropic` | `fastmcp[anthropic]`; SDK 0.48 to 1.x (1.x custom HTTP clients must be httpx2) |
| `GoogleGenaiSamplingHandler(default_model=)` | `fastmcp.client.sampling.handlers.google_genai` | `fastmcp[gemini]` |

Gotcha: a `sampling_handler` alone advertises plain sampling, so servers won't send tools.
Pass `sampling_capabilities` when your handler forwards tools. The handler never runs tools;
it returns the model's tool calls and the server runs them and asks again.

### Elicitation

- `response_type` is a dataclass FastMCP builds from the requested JSON schema. A scalar
  request yields a dataclass with one `value` field. URL requests and empty-object schemas
  give `None`; accept them with `ElicitResult(action="accept")`.
- Returning data (a `response_type` instance or a dict) means accept. For control, return
  `ElicitResult(action="accept", content=...)`, `"decline"` or `"cancel"` (no content).
- `params.requested_schema` holds the raw schema; URL requests carry `params.url`.
- Imports: `from fastmcp.client.elicitation import ElicitResult, ElicitRequestParams,
  RequestContext`.

### Logging, progress, notifications

- No `log_handler`: logs go to the Python logger `fastmcp.client.from_server` at matching
  levels (`notice`→INFO, `alert`/`emergency`→CRITICAL). `LogMessage.data` is any JSON;
  FastMCP servers send `{"msg": ..., "extra": ...}`, but check the type before `.get`.
- `progress_handler` per call overrides the client-level one.
- `MessageHandler` hooks: `on_message`, `on_exception`, `on_notification`,
  `on_tool_list_changed`, `on_resource_list_changed`, `on_prompt_list_changed`,
  `on_resource_updated`, `on_progress`, `on_logging_message`, `on_cancelled`. It never sees
  server requests; those go to the dedicated handlers above.
- Modern servers have no standing channel, so list-change and resource-update events arrive
  only on a stream you open:

```python
from mcp.client.subscriptions import ListenNotSupportedError, SubscriptionLost

async with client.listen(tools_list_changed=True) as sub:   # also prompts_/resources_list_changed,
    async for event in sub:                                 # resource_subscriptions=[uris]
        tools = await client.list_tools()
```

- The stream raises `SubscriptionLost` when the server restarts or the connection drops;
  events are not replayed, so reconnect and refetch. On legacy connections `listen()` raises
  `ListenNotSupportedError` and notifications go to the message handler. With a cache on,
  the matching cached list is cleared before each event is yielded.
- Servers can disable listen streams (`FASTMCP_ENABLE_SUBSCRIPTIONS_LISTEN=false`); `listen()`
  then fails with `-32601`.

## Background tasks

Opt-in twice: install `fastmcp[tasks]` and **import `fastmcp_tasks`** somewhere in the
process (that import turns tasks on for every `Client`), and connect on the modern era.
Without both, the client never advertises tasks and the server runs the tool synchronously.

- Plain `call_tool` already handles tasked tools: it polls to the end and returns the normal
  result. Use it unless you need the handle.
- `call_tool_task(client, name, arguments, *, timeout=, raise_on_error=True, version=,
  meta=)` returns a `ToolTask` at once; it raises `ToolError` if the server did not run the
  call as a task.

| `ToolTask` | Does |
|---|---|
| `task.task_id` | id |
| `await task.status()` | `.status` is `working`, `input_required`, `completed`, `failed` or `cancelled` |
| `await task.wait(state=, timeout=)` | poll without answering input requests |
| `await task.result()` / `await task` | drive to the end, answering input, return the result |
| `await task.cancel()` | cooperative; the task may still finish |

A task that asks for input is answered by your `elicitation_handler`; without one it raises
`ToolError` instead of hanging. Failed or cancelled tasks raise `ToolError` unless
`raise_on_error=False`.

## ClientGroup

`ClientGroup({"name": client, ...})` (4.0+) holds several independent clients, each with its
own era, auth, handlers and cache, and routes namespaced calls to the owner.

| | `Client(config)` | `ClientGroup` |
|---|---|---|
| Connections | one aggregate endpoint (proxy chain) | one per server |
| Era | shared; any legacy backend drags all to legacy | each negotiates its own |
| Handlers/auth | shared | per client |

- Tool `get_weather` on client `modern` is listed as `modern_get_weather`. A one-client group
  is a valid way to get just the prefix.
- `list_tools()` refreshes routes (past any cache); the first `call_tool` loads them lazily,
  then unknown names fail locally.
- `resolve_tool(name)` returns a `ToolRoute` with `server_name`, `client` and
  `upstream_name`, so framework adapters can bind each tool to its real client and keep
  that client's input loops and handlers.
- `ClientGroup.from_config(config, default_mode="auto")` builds one client per entry; an
  entry may carry its own `mode` and `timeout` (ms).
- Entering the group is optional and reentrant; it connects every member on first entry and
  disconnects on last exit. Routes survive the context as long as the owning client is
  connected.
- `list_skills()` returns skills keyed by server name (4.2+), only from clients created
  with `SkillsClientExtension()`; `get_skill(server_name, uri)`.

## Client-only package

`pip install "fastmcp-slim[client]"` (add `,openai`, `,anthropic` or `,gemini` for sampling
handlers). Same `from fastmcp import Client` import.

| Works in slim | Needs full `fastmcp` |
|---|---|
| HTTP and stdio transports | in-memory clients on a `FastMCP` object |
| single-server config dicts | multi-server configs, tool transforms, tag filters |
| handlers, auth, tasks via extras | servers, apps, proxies, server auth, middleware |

Use slim when a framework only needs to connect to MCP servers.

## fastmcp-remote

A stdio-to-HTTP bridge for hosts that can only launch a local command (same shape as the npm
`mcp-remote`). It builds one FastMCP client for the URL and serves it over stdio.

```json
{"mcpServers": {"linear": {"command": "uvx", "args": ["fastmcp-remote", "https://mcp.linear.app/mcp"]}}}
```

| Flag | Meaning |
|---|---|
| `--transport http\|sse` | default `http` |
| `--header "Name: Value"` | repeatable; splits at the first colon; `${VAR}` expands env vars |
| `--auth oauth\|none` | OAuth by default unless an `Authorization` header is given |
| `--verify <bundle>\|false` | TLS; `SSL_CERT_FILE` also works |
| `--resource <name>` | separate token storage per remote identity |
| `--host`, `--auth-timeout` | OAuth callback host (default `localhost`), wait (default 300 s) |
| `--ignore-tool <glob>` | hide tools, repeatable |
| `--debug`, `--silent` | logging |

- Give the full endpoint (`http://localhost:8000/mcp`, not the bare host).
- It connects upstream when the host initializes the bridge, so a bad URL or failed auth
  shows up as a failed server in the host.
- Tokens live in `~/.fastmcp/remote` (`FASTMCP_REMOTE_CONFIG_DIR` to move). A fixed callback
  port goes after the URL: `fastmcp-remote <url> 3334 --host 127.0.0.1`.
- Windows hosts may mangle spaces in args: put the value in `env` and use
  `"Authorization:${AUTH_HEADER}"`.
- For running local server files or dev reloads use `fastmcp run`, not this bridge.

## Gotchas, in one place

- Pass `Path("server.py")`, not `"server.py"`.
- Stdio servers don't see your shell's secrets unless you pass `env=`.
- Timeouts raise `MCPError`/`REQUEST_TIMEOUT`, not `ToolError`.
- Config entry timeouts are milliseconds.
- Code that needs `ping()` or a session id, or a server that pushes requests, needs
  `mode="legacy"`; tasks, `listen()`, caching and extensions need modern.
- Tool-using sampling needs `sampling_capabilities`.
- Tasks need the `fastmcp_tasks` import.
- Over 1 MiB per SSE event needs an explicit `StreamableHttpTransport(max_sse_event_size=)`.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
