# Middleware and operations: middleware, state, tasks, events, storage, telemetry, testing

The runtime side of a FastMCP 4 server: middleware hooks and the built-in middleware,
session state, background tasks, events, storage backends, OpenTelemetry tracing and usage
metrics, writing protocol extensions, serving Agent Skills, and testing with the in-memory
client and pytest. Providers, mounting, proxies and transforms are in
`composition-and-transforms.md`.

Sources: https://gofastmcp.com/servers/middleware,
https://gofastmcp.com/servers/sessions,
https://gofastmcp.com/servers/tasks,
https://gofastmcp.com/servers/events,
https://gofastmcp.com/servers/storage-backends,
https://gofastmcp.com/servers/telemetry,
https://gofastmcp.com/servers/extensions,
https://gofastmcp.com/servers/skills,
https://gofastmcp.com/servers/testing

## Middleware

FastMCP-only (not in the MCP spec). Each middleware wraps the rest of the chain: code before
`await call_next(context)` runs on the way in, code after it on the way out. Not calling
`call_next` ends the request.

```python
from fastmcp.server.middleware import Middleware, MiddlewareContext

class Audit(Middleware):
    async def on_call_tool(self, context: MiddlewareContext, call_next):
        name = context.message.name              # arguments: context.message.arguments
        result = await call_next(context)        # a ToolResult
        return result

mcp.add_middleware(Audit())                      # or FastMCP(middleware=[...])
```

**Hooks**, general to specific (all of the matching ones fire for one request):

| Level | Hooks |
|---|---|
| Every message | `on_message` |
| By kind | `on_request`, `on_notification` |
| By operation | `on_call_tool`, `on_read_resource`, `on_get_prompt`, `on_list_tools`, `on_list_resources`, `on_list_resource_templates`, `on_list_prompts`, `on_initialize`, `on_discover` |
| Everything, no dispatch | override `__call__` |

- `MiddlewareContext` has `method`, `source`, `type`, `message`, `timestamp` and
  `fastmcp_context` (the `Context`, when there is one).
- List hooks receive FastMCP objects (`list[Tool]` etc.) before MCP conversion, so they can
  filter. **Filter the matching call hook too**, or hidden tools stay callable by name.
- Component metadata (tags) is not on the message: look it up with
  `await context.fastmcp_context.fastmcp.get_tool(name)`, which returns `None` when the tool is
  missing or hidden from this caller.
- **4.0:** `on_message`, `on_request` and `on_notification` see *every* inbound message,
  including `notifications/cancelled`, `notifications/initialized` and requests that fail
  validation before reaching a handler (they arrive as errors raised from `call_next`).
- **4.0, guard tools:** each round of a multi-round call is a full pass through the chain. An
  asking round returns an `InputRequiredToolResult` (a `ToolResult` subclass) as an ordinary
  result, not an error; check with `isinstance` if you need to treat asks differently.
- `on_initialize` serves only handshake-era clients; modern clients arrive via `on_discover`.
  Reject a client by raising **before** `call_next()`: raising afterwards is only logged and
  the client still gets a successful response. The params expose `client_info` (snake_case).
- `ctx.request_context` can be empty (for example during initialization): check it before
  reading `ctx.session_id` / `ctx.request_id`; `get_http_headers()` works regardless.
- Deny by **raising**: `ToolError` for tools, `ResourceError` for resources, `PromptError`
  for prompts, `McpError` otherwise. Never return an error value or skip `call_next` silently.
- Resource authorization belongs in `check_resource_access(self, context)` (raise
  `AuthorizationError`), not `on_read_resource`. It also gates Skills discovery. If you override
  `on_read_resource` as well, call `super().on_read_resource(...)` so the check still runs.
- State for tools: `await context.fastmcp_context.set_state("user_id", v)` in middleware,
  `await ctx.get_state("user_id")` in the tool. Request-scoped; it does not cross a mount
  unless both servers share a `session_state_store`.
- **Composition:** parent middleware runs for every request, including mounted ones; a
  child's middleware runs only for its own components, after the parent's.
- Reach for a transform rather than middleware to rename or reshape components.

### Built-in middleware

| Class | Module (`fastmcp.server.middleware.…`) | Does | Key options |
|---|---|---|---|
| `UsageMiddleware` | `usage` | OTel metric `mcp.server.operation.duration` for `tools/call` and `prompts/get` | `user_id_salt`, `user_id="hashed"/"raw"/"omit"` |
| `ErrorHandlingMiddleware` | `error_handling` | Logs and counts exceptions, maps them to JSON-RPC codes | `include_traceback`, `transform_errors=True`, `error_callback` |
| `RetryMiddleware` | `error_handling` | Exponential-backoff retries | `max_retries`, `retry_exceptions` |
| `RateLimitingMiddleware` | `rate_limiting` | Token bucket | `max_requests_per_second=10.0`, `burst_capacity`, `get_client_id` |
| `SlidingWindowRateLimitingMiddleware` | `rate_limiting` | Sliding time window, no bursts | `max_requests`, `window_minutes` |
| `TimingMiddleware` / `DetailedTimingMiddleware` | `timing` | Logs durations (overall / per operation) | |
| `LoggingMiddleware` / `StructuredLoggingMiddleware` | `logging` | Human-readable / JSON logs | `include_payloads=False`, `max_payload_length=1000`, `logger` |
| `ResponseCachingMiddleware` | `caching` | TTL cache for calls, reads and listings | `*_settings`, `cache_storage` |
| `ResponseLimitingMiddleware` | `response_limiting` | Truncates big tool output | `max_size=1_000_000`, `tools`, `truncation_suffix` |
| `PingMiddleware` | `fastmcp.server.middleware` | Keep-alive pings on stateful HTTP | `interval_ms=30000` |
| `AuthMiddleware` | `fastmcp.server.middleware` | Authorization checks, including resource access | `auth=` |

**Order.** Combining both pages' advice: `UsageMiddleware` first (so it measures the whole
request and sees the error the client gets), then `ErrorHandlingMiddleware`, then rate
limiting, timing, logging. Add `UsageMiddleware` to only one server in a mount tree, or child
calls are counted twice.

Gotchas:

- `UsageMiddleware()` with the default `"hashed"` user id and no `user_id_salt` raises
  `ValueError`. Keep the salt stable across replicas. Unauthenticated servers: `user_id="omit"`.
- `ErrorHandlingMiddleware(transform_errors=True)` maps by the *chained cause* first:
  `ValueError`/`TypeError` give -32602, `KeyError`/`FileNotFoundError` give -32002 on
  `resources/*` and -32001 elsewhere, `PermissionError`/`TimeoutError` give -32000, the rest
  -32603. So a `ToolError` raised from a `ValueError` becomes -32602. Existing `MCPError`s pass
  unchanged. It logs every exception at `ERROR` regardless of its `log_level`. Use
  `transform_errors=False` to keep logging but leave responses to the normal handlers. It is
  not needed for tools to return error results.
- Caching keys include method, arguments, requested version and the caller's **access token**.
  Callers without a token (including stdio) share one partition. Headers and session state are
  not in the key: exclude tools whose output depends on them
  (`CallToolSettings(excluded_tools=[...])`). Settings classes: `ListToolsSettings`,
  `CallToolSettings`, `ListResourcesSettings`, `ReadResourceSettings`, `ListPromptsSettings`,
  `GetPromptSettings`, each with `enabled` and `ttl`.
- `ResponseLimitingMiddleware` truncates to one `TextContent`, so it **drops `outputSchema`**
  from `tools/list` for every tool it limits; scope it with `tools=[...]`.

## Session state (4.0+)

The 2026-07-28 protocol is stateless: nothing survives on the connection between requests.
FastMCP's answer is server-side state keyed to the authenticated user.

| Shape | Declare | In the input schema? | Needs |
|---|---|---|---|
| One bucket per user | `session: UserSession` parameter | No (injected) | Authentication |
| Many buckets per user | `session_id: SessionId` parameter, then `await get_session(session_id)` | Yes, as a string | `mcp.add_provider(SessionProvider())` |

```python
from fastmcp.server.sessions import SessionId, SessionProvider
from fastmcp.server.dependencies import get_session

mcp.add_provider(SessionProvider())              # adds create_session / end_session

@mcp.tool
async def add_to_cart(item: str, session_id: SessionId) -> int:
    session = await get_session(session_id)
    cart = await session.get("cart", default=[])
    await session.set("cart", cart + [item])
    return len(cart) + 1
```

- `Session` API: `get(key, default=None)`, `set`, `delete`, `clear()` (empties, id stays
  valid), `session.id` (`None` for `UserSession`). Values are stored as JSON.
- Only ids minted by `create_session` for *this* user resolve; anything else raises.
- Keys are user first, then id. Two users with the same id never meet. A token without `sub`
  is keyed to the token itself, so state is lost on token refresh unless the verifier sets
  `subject`.
- **Without auth, an id is a bearer handle**: whoever holds it owns the session. Fine for a
  single-user server, never for multi-tenant use.
- If you mint your own ids, take plain `str` arguments and skip `SessionProvider`.
- Storage is `FastMCP(session_state_store=...)`, in memory by default. FastMCP sets no TTL, so
  expiry is the store's job (for example `TTLClampWrapper(store, ..., missing_ttl=3600)` from
  `key_value.aio.wrappers.ttl_clamp`).
- `ctx.set_state` is per request (values carry a one-day TTL); session state spans requests.

## Background tasks (4.0+: an extension)

`pip install "fastmcp[tasks]"`. Implements the MCP tasks extension on Docket: the client gets
a task id at once, polls, then fetches the result.

```python
from fastmcp_tasks import TasksExtension

mcp.add_extension(TasksExtension())              # url/concurrency or FASTMCP_DOCKET_* env

@mcp.tool(task=True)                             # = TaskConfig(mode="optional")
async def crunch(n: int) -> str: ...
```

| `TaskConfig(mode=...)` | Client without tasks capability | Client with it |
|---|---|---|
| `"forbidden"` (`task=False`, default) | Runs inline | Runs inline |
| `"optional"` (`task=True`) | Runs inline | Background |
| `"required"` | Error: missing capability | Background |

- `task=True` on a server **without** `TasksExtension` raises at startup; on a sync function it
  raises `ValueError` at registration. Only tools take `task=`.
- `FastMCP(tasks=True)` makes every tool task-capable, so sync tools then need `task=False`.
- Modern protocol only: a `mode="legacy"` client always gets inline execution.
- Calls made from inside the server (`ctx.fastmcp.call_tool()`, search's `call_tool`,
  CodeMode's `execute`) always run in the foreground; a `"required"` tool fails there.
- `TaskConfig(poll_interval=timedelta(...))` is a ceiling; the client backs off towards it.
- Backend: `memory://` (default, single process, lost on restart, about 250 ms pickup) or
  `redis://` / Valkey (persistent, scalable). Extra workers:
  `python -m fastmcp_tasks.worker_cli worker server.py`, Redis only. Tools registered after
  startup are not known to workers.
- Env: `FASTMCP_DOCKET_URL`, `_NAME`, `_CONCURRENCY` (10), `_EXECUTION_TTL` (`PT15M`),
  `_PARENT_TASK_SPANS`, plus `FASTMCP_TASKS_ENCRYPTION_KEY`.
- **Credentials at rest:** a task stores the caller's access token and *all* inbound headers so
  the worker can restore them. On Redis that is plaintext JSON unless
  `FASTMCP_TASKS_ENCRYPTION_KEY` is set, identically, on every server and worker. With a key,
  a snapshot that cannot be decrypted fails the task (fail closed): drain the queue before
  rolling or rotating keys. Arguments and gathered input stay plaintext.
- Rotating Redis credentials: `TasksExtension(credential_provider=...)` (a redis-py
  `CredentialProvider`; streaming providers are rejected).
- Asking the user mid-task: return an `InputRequiredResult` (the guard pattern) and read
  `ctx.input_responses` on re-entry. `await ctx.elicit()` inside a task **raises**.
- Progress: `progress: Progress = Progress()` (`fastmcp.dependencies`) with `set_total`,
  `increment`, `set_message`; works inline too. Docket extras: `CurrentDocket()`,
  `CurrentWorker()` from `fastmcp_tasks.dependencies`, and `docket.Retry`.

## Events (experimental)

`pip install "fastmcp[events]"`, import from `fastmcp_events` (the old
`fastmcp.experimental.events` module is gone; APIs may change without deprecation).
Server-to-client notifications for things that happen outside a request (SEP-3415).

```python
from pydantic import BaseModel
from fastmcp_events import EventsExtension

events = EventsExtension()
mcp.add_extension(events)

@events.event("build.finished")
class BuildFinished(BaseModel):
    """A CI build finished."""
    repo: str
    ok: bool
    def for_subscription(self, repo: str | None = None) -> "BuildFinished | None":
        return self if repo in (None, self.repo) else None
```

- `for_subscription`'s keyword parameters become the subscription's input schema; return the
  event, a modified copy, or `None` to skip. It must be synchronous and do no I/O.
- **Getting events in:** `await events.emit(model, event_id=...)` from a webhook route or from
  an `@events.source` coroutine (one copy per server, restarted with backoff, resumes from
  `feed.position` / `feed.save_position()`). If the upstream has readable history, use
  `@events.reader(Model)` returning `EventBatch(events=..., cursor=...)` instead; such a type
  cannot also be emitted into.
- Always pass the upstream's stable `event_id`: clients de-duplicate on it, and generated ids
  differ on every emit or poll.
- Delivery: poll and push are on by default; push needs a host that holds responses open
  (`EventsExtension(push=False)` on serverless or with `json_response=True`). Webhooks need
  `EventsExtension(webhooks=WebhookDelivery())` and server auth; payloads are signed with
  Standard Webhooks.
- The default log is in-memory, per process, the last 1,000 events per type (`emit_buffer`).
  For restarts or replicas use `RedisEventLog(url)` from `fastmcp_events.redis_log`, which
  also leases each source to one replica. Run sources in a separate worker with
  `sources=False` on the replicas and `events.run_sources` in the worker.
- Events are **not** exposed through mounts or proxies: add the extension to the server
  clients connect to.
- Client: `Client(..., extensions=[EventsClientExtension()])`, then `list_events(client)`,
  `subscribe_events(client, "type", {...})` (async-iterate, store `.cursor` to resume),
  `subscribe_webhook(...)`, `verify_webhook(...)`.

## Storage backends

Caching, session state and OAuth state use py-key-value-aio stores (`key_value.aio.stores.*`).

| Store | Use for | Watch out |
|---|---|---|
| `MemoryStore` (default) | Development, one process | Lost on restart |
| `FileTreeStore` | One server that must persist | **Pass both V1 sanitization strategies**, or URL-like keys crash with `FileNotFoundError`; changing strategy later breaks existing data |
| `RedisStore` (`py-key-value-aio[redis]`) | Several replicas | Wrap in `PrefixCollectionsWrapper` when servers share one Redis |
| DynamoDB, MongoDB, Valkey and others | Existing infrastructure | Check each backend's maturity first |

- Where they plug in: `ResponseCachingMiddleware(cache_storage=...)`,
  `FastMCP(session_state_store=...)`, OAuth providers' `client_storage=`, and the client's
  `OAuth(token_storage=...)`.
- OAuth stores are encrypted with `FernetEncryptionWrapper` by default. A custom store must be
  wrapped explicitly, or tokens are stored in plaintext. The default signing key and disk
  store are for development only.

## Telemetry

Instrumented with the OpenTelemetry **API** only: spans are no-ops until you install an SDK.
Quickest route: `opentelemetry-instrument fastmcp run server.py` with `OTEL_*` variables.

| `FASTMCP_TELEMETRY_MODE` (4.0+) | FastMCP spans | Trace context |
|---|---|---|
| `native` (default) | Yes | Propagated |
| `propagation_only` | No | Propagated (use when another layer owns MCP spans) |
| `off` | No | Untouched |

- Span names: `tools/call {name}`, `resources/read` (URI in `mcp.resource.uri`),
  `prompts/get {name}`, `tasks/{get,update,cancel}`, the list methods; mounted servers add
  `delegate {name}`. One `SERVER` span per request; nested and mounted calls are `INTERNAL`.
- Attributes follow the MCP semantic conventions (`mcp.method.name`, `gen_ai.tool.name`,
  `error.type`, …) plus `fastmcp.*` (`component.key`, `provider.type`, `delegate.*`,
  `proxy.*`). **Upgrading from 3.1 or earlier:** the `rpc.system/service/method` attributes
  are gone; rekey dashboards on `mcp.method.name`.
- Tool exceptions are recorded with `error.type = "tool_error"`.
- Custom spans: `get_tracer()` from `fastmcp.telemetry`. Skip FastMCP spans for one block with
  `suppress_fastmcp_telemetry()`.
- Background tasks run in a separate trace linked to the submission;
  `TasksExtension(parent_task_spans=True)` nests them instead (and inherits sampling).
- Logs: your own loggers reach OTel directly. To export `fastmcp.*` records too, set
  `FASTMCP_LOG_ENABLED=false`. `ctx.info()` goes to the client, not to OTel at `INFO`. Console
  exporters write to stdout, which breaks stdio transport.
- Metric names track semantic conventions that are still moving upstream: pin the version if
  alerts depend on them.

## Extensions (4.0+)

Protocol features outside the core spec, named `vendor-prefix/name` and negotiated per request.
Tasks and events are built on this public interface.

```python
from fastmcp.server.extensions import ServerExtension

class Uploads(ServerExtension):
    identifier = "com.example/uploads"           # validated at class definition
    def settings(self): return {"maxBytes": 10_000_000}

mcp.add_extension(Uploads())                     # before the server starts
```

| Override | Gives |
|---|---|
| `settings()` | Data under `capabilities.extensions[identifier]` |
| `methods()` returning `MethodBinding(method, params_type, handler)` | New request methods; binding a core method such as `tools/call` raises |
| `intercept_tool_call(params, context, call_next)` | Last gate before every tool body, after middleware; first registered is outermost |
| `lifespan()` | Owned resources, entered at the root server |
| `clone()` | One fresh instance per receiving server |

- **The framework does not filter callers.** Check
  `context.client_extension_settings(identifier)` (or `self.client_settings(ctx)` in a
  handler) before changing what a caller gets back.
- Adding an extension after the lifespan has started raises; two explicit registrations with
  one identifier raise.
- **4.1:** `auto_register = True` lets providers bundle the extension via
  `required_extensions()`; an explicit registration on the receiving server wins and sets the
  configuration.
- Client side: `Client(extensions=[...])` with a `ClientExtension`, or `advertise(id, settings)`
  (from `mcp.client`) to only declare support.

## Skills over MCP (4.2+)

Publish Agent Skills (`SKILL.md` plus files) as `skill://` resources with Skills-extension
discovery. Every skill provider registers `SkillsExtension` itself.

| Provider (`fastmcp.skills.provider`) | Source |
|---|---|
| `SkillCatalogProvider([skill, ...])` | `Skill` objects; override `load_skills()` for per-request catalogs |
| `SkillsDirectoryProvider("skills", reload=False)` | Every skill folder under the roots |
| `SkillManifestProvider` subclass | `load_manifests()` + `read_file()` for object stores |

- Build a `Skill(name=, description=, instructions=, files={...})` from `fastmcp`, or use
  `Skill.from_directory()`, `Skill.from_package()`, `Skill.from_files()`. Names: 1-64 lowercase
  characters, digits and hyphens, matching the folder; at most 512 files and 16 MiB.
- Dynamic loaders run once per request and must return the same bytes for unchanged data:
  clients verify every file against the manifest's size and SHA-256.
- Per-user skills: read `get_access_token()` in `load_skills()`. A skill is listed only if the
  caller may read **every** file (via `AuthMiddleware` or `check_resource_access`).
- Mounting with a namespace re-prefixes URIs (`skill://team/...`); proxies need
  `create_proxy(url, skills=True)`.
- Client: `Client(url, extensions=[SkillsClientExtension()])`, then `list_skills()`,
  `get_skill(uri)`, `read_skill(uri)` and `skill.to_directory(path, overwrite=False)`.
  Check with `fastmcp list server.py --skills`.
- **Deprecated:** `fastmcp.server.providers.skills` and `fastmcp.utilities.skills` (4.1 API) go
  in 4.3; the old protocol `Skill` type is now `MCPSkill`.

## Testing

Pass the server object to `Client` and it connects in-process over `FastMCPTransport`: no
subprocess, no port, real tracebacks, and the lifespan runs on connect. Keep stdio/HTTP
transports for checks of the deployed process (CLI, env, HTTP auth).

```python
# pyproject: [tool.pytest.ini_options] asyncio_mode = "auto"   (needs pytest-asyncio)
import pytest
from fastmcp import Client
from fastmcp.exceptions import ToolError
from server import mcp

@pytest.fixture
async def client():
    async with Client(mcp) as c:
        yield c

async def test_add(client):
    assert (await client.call_tool("add", {"x": 1, "y": 2})).data == 3

async def test_divide_by_zero(client):
    with pytest.raises(ToolError, match="zero"):
        await client.call_tool("divide", {"x": 1, "y": 0})
    assert (await client.call_tool("divide", {"x": 1, "y": 0}, raise_on_error=False)).is_error
```

- Resources: `read_resource(uri)` returns contents (`[0].text`); templates are read by filled
  URI; `list_resource_templates()` shows `uri_template`. Prompts:
  `get_prompt(name, args).messages`.
- Use `pytest.mark.parametrize` for input tables; `inline-snapshot` for listings;
  `dirty-equals` for values that vary.
- Spans in tests: install an `InMemorySpanExporter` in a **session-scoped** fixture (the global
  tracer provider can only be set once) and `clear()` it per test; `await mcp.call_tool(...)`
  directly also produces spans.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
