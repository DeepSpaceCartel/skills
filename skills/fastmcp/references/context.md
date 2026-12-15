# Context, dependency injection and talking back to the client

What a handler can reach while it runs in FastMCP 4: the per-request `Context`, injected
dependencies (built-in and your own `Depends()`), the server lifespan, request and session
state, logging and progress sent to the client, asking the user for input (elicitation),
getting text generated (sampling), and the agent-feedback tool. For each, what the client
and the protocol era must support. Building tools, resources and prompts is in
`components.md`.

Sources: https://gofastmcp.com/servers/context,
https://gofastmcp.com/servers/dependency-injection, https://gofastmcp.com/servers/lifespan,
https://gofastmcp.com/servers/logging, https://gofastmcp.com/servers/progress,
https://gofastmcp.com/servers/elicitation, https://gofastmcp.com/servers/sampling,
https://gofastmcp.com/servers/agent-feedback, https://gofastmcp.com/servers/sessions

## First: which protocol era is the client on?

FastMCP 4 serves two eras from one server, and the era decides what a handler may do.
`fastmcp.Client` defaults to `mode="auto"`, which picks the modern era whenever the server
offers it; `mode="legacy"` keeps a client on the handshake era.

| Capability | Handshake era (up to `2025-11-25`) | Modern era (`2026-07-28`, stateless) |
|---|---|---|
| `ctx.info()` etc., `ctx.report_progress()` | works | works (notifications ride the open response) |
| `ctx.elicit()` | works | **raises** an era error |
| Return `InputRequiredResult` (guard pattern) | **raises** an era error | works |
| Sampling / roots from the client | not available (`ctx.sample()`, `ctx.list_roots()` removed in v4) | guard pattern |
| `ctx.set_state()` surviving to the next call | yes, within the session | **no**; use session state |
| `ctx.session_id` | stable per session | new on every request |
| `logging/setLevel` from the client | honoured | no session to hold it; client filters |
| List-changed notifications | `ctx.send_notification(...)` to the caller | `mcp.notify_*_changed()` over listen streams |

To serve both, branch on `ctx.request_context.protocol_version`.

## Getting the Context

Three ways, all request-scoped. Dependency parameters never appear in the input schema.

```python
from fastmcp import FastMCP, Context
from fastmcp.dependencies import CurrentContext
from fastmcp.server.dependencies import get_context

mcp = FastMCP("Demo")

@mcp.tool
async def a(path: str, ctx: Context) -> str:                    # 1. type hint
    await ctx.info(f"reading {path}")
    return "ok"

@mcp.tool
async def b(path: str, ctx: Context = CurrentContext()) -> str:  # 2. explicit (preferred in docs)
    return "ok"

async def helper() -> None:                                      # 3. from nested code
    await get_context().debug("deep in a helper")
```

- The type hint works under any parameter name, and also as `Context | None` or inside
  `Annotated[...]`. It works on tools, resources, templates and prompts alike.
- `Context` is importable from `fastmcp` and from `fastmcp.server.context`.
- **A new Context per request.** Nothing set on it carries to the next call.
- Outside a request, `get_context()` raises `RuntimeError` and most methods fail. Exceptions:
  `ctx.list_resources()` and `ctx.list_prompts()` also work on a bare
  `Context(fastmcp=server)`. `get_context()` is server-only; don't call it in client code.
- Context methods are coroutines, so handlers that use them are normally `async def`.

## What the Context offers

| Need | API |
|---|---|
| Log to the client | `await ctx.debug/info/warning/error(msg, extra={...})`, `await ctx.log(msg, level=, logger_name=, extra=)` |
| Progress | `await ctx.report_progress(progress, total=None, message=None)` |
| Read own resources / prompts | `await ctx.list_resources()`, `await ctx.read_resource(uri)` (returns `ResourceResult`, content in `.contents[0].content`), `await ctx.list_prompts()`, `await ctx.get_prompt(name, arguments)` |
| Ask the user (handshake) | `await ctx.elicit(message, response_type, ...)` |
| Ask the client (modern) | return `InputRequiredResult`; read `ctx.input_responses`, `ctx.request_state` |
| Request-scoped values | `await ctx.set_state(key, value, serializable=True)`, `get_state(key)` (`None` if unset), `delete_state(key)` |
| Per-session visibility | `await ctx.enable_components(...)`, `disable_components(...)`, `reset_visibility()` |
| Notify the caller | `await ctx.send_notification(mcp_types.ToolListChangedNotification())` |
| Lifespan values | `ctx.lifespan_context` (dict) |
| Server | `ctx.fastmcp` |
| Request facts | `ctx.request_id`, `ctx.client_id` (from request metadata, may be `None`), `ctx.session_id`, `ctx.transport` (`"stdio"`, `"sse"`, `"streamable-http"` or `None`) |
| Raw request | `ctx.request_context` (`None` before the session exists), `.meta` (a plain dict or `None`: use `meta.get("k")`, not `meta.k`), `.protocol_version` |
| Extension support | `ctx.client_supports_extension(extension_id)`, e.g. to fall back from an MCP Apps UI to text |

Background-task contexts also expose `ctx.is_background_task` and `ctx.task_id`.

## Dependency injection

Powered by the `uncalled-for` engine (shared with Docket). Core injection needs no extra
install; task-only dependencies need `fastmcp[tasks]`.

### Built-ins

| Inject with (from `fastmcp.dependencies`) | Function form (from `fastmcp.server.dependencies`) | Gives | When absent |
|---|---|---|---|
| `CurrentContext()` or a `Context` hint | `get_context()` | the request `Context` | `RuntimeError` outside a request |
| `CurrentFastMCP()` | `get_server()` | the `FastMCP` instance | |
| `CurrentRequest()` | `get_http_request()` | Starlette `Request` | `RuntimeError` on stdio and in background tasks |
| `CurrentHeaders()` | `get_http_headers()` | header dict | `{}`; restored inside tasks started over HTTP |
| `CurrentAccessToken()` | `get_access_token()` | `AccessToken` (`client_id`, `scopes`, `expires_at`, `claims`) | injection raises; function returns `None` |
| `TokenClaim("sub")` | | one claim's value | `RuntimeError` listing the available claims |
| `Progress()` | | progress tracker (`set_total`, `increment`, `set_message`) | in-memory outside a Docket worker |

**Gotcha:** `get_http_headers()` drops `host`, `content-length`, and the credential headers
`authorization` and `cookie`, so forwarding them never leaks a session to another origin.
Ask for one with `get_http_headers(include={"cookie"})`, or everything with
`include_all=True`. `CurrentHeaders()` keeps both credential headers.

`CurrentDocket()` and `CurrentWorker()` moved to `fastmcp_tasks.dependencies` in v4;
importing them from `fastmcp.dependencies` raises `ImportError` with a pointer.

### Your own dependencies

```python
from typing import Annotated
from contextlib import asynccontextmanager
from fastmcp.dependencies import Depends, CallArgument

def get_config() -> dict:
    return {"api_url": "https://api.example.com"}

Config = Annotated[dict, Depends(get_config)]        # 4.2.0+: dependency in the annotation

@asynccontextmanager
async def get_db():
    db = await connect()
    try:
        yield db
    finally:
        await db.close()                              # runs after the handler, even on error

def get_account(user_id: str = CallArgument()) -> dict:   # 4.0+: reads the tool's own argument
    return {"id": user_id}

@mcp.tool
async def show(user_id: str, config: Config,
               db=Depends(get_db), account: dict = Depends(get_account)) -> str: ...
```

Rules:

- `Depends()` takes sync functions, async functions and async context managers. Factories
  may themselves depend on other factories.
- **Cached per request:** one factory used twice in a request's dependency tree runs once.
- Annotated form (4.2.0+): the parameter keeps its real type for type checkers, and a direct
  call that omits it fails with `TypeError`. Using **both** an annotated dependency and a
  `Depends()` default on one parameter raises `TypeError`.
- `CallArgument()` reads the argument of the same name; `CallArgument("owner")` names it;
  `optional=True` yields `None` if no such parameter exists. If the tool does not declare
  the named parameter, the argument **appears in the tool's schema anyway**, and only the
  dependency receives it (required unless `default=` is given). Cycles raise `CycleError`.
- Bindings (4.0+): `Depends(get_account, user_id=CallArgument("owner"))` wires a factory
  without editing it. Two uses share a cached result only when their bindings match.
- Clients cannot override an injected parameter: a client argument with the same name is
  dropped before resolution.
- This is the v4 replacement for the removed `exclude_args=`: hide a value from the model by
  injecting it.

## Lifespan

Runs once per server start and stop, however many clients connect.

```python
from fastmcp import FastMCP, Context
from fastmcp.server.lifespan import lifespan

@lifespan
async def db_lifespan(server):
    pool = await open_pool()
    try:
        yield {"pool": pool}            # becomes ctx.lifespan_context
    finally:
        await pool.close()

@lifespan
async def config_lifespan(server):
    yield {"config": load_config()}

mcp = FastMCP("App", lifespan=config_lifespan | db_lifespan)

@mcp.tool
async def count(ctx: Context) -> int:
    return await ctx.lifespan_context["pool"].fetchval("select 1")
```

- Always put teardown in `finally` so cancellation still cleans up.
- `|` composes: enter left to right, exit right to left, dicts merged (later keys win).
- A plain `@asynccontextmanager` still works when passed alone; to compose it, wrap it in
  `ContextManagerLifespan(...)` (from `fastmcp.server.lifespan`).
- Mounted in FastAPI: `FastAPI(lifespan=combine_lifespans(app_lifespan, mcp_app.lifespan))`
  with `combine_lifespans` from `fastmcp.utilities.lifespan` and `mcp_app = mcp.http_app()`
  (or just `lifespan=mcp_app.lifespan`). Leave it out and the MCP session manager never
  starts.

## Request state vs session state

| | Request state | Session state |
|---|---|---|
| API | `ctx.set_state` / `get_state` / `delete_state` | `UserSession` parameter, or `SessionId` + `get_session()` |
| Lives | one request (middleware to handler) | across requests, in `session_state_store` |
| Typical use | a middleware resolves the caller or opens a client once; tools read it | carts, preferences, conversation memory |
| Era | both | both (built for the stateless era) |

- `set_state(..., serializable=False)` holds live objects (an `httpx` client, a DB
  connection) for the current call only; mounted child servers see it within that request.
- Serializable values go to the server's own store; each mounted server has its own, so
  share one `session_state_store` to share them.
- **Gotcha:** on handshake connections serializable request state happens to persist for
  the session. Code that relied on that breaks on modern connections. Use session state.
- `UserSession` (from `fastmcp.server.sessions`) is injected, hidden from the schema, and
  keyed to the authenticated user; it **requires auth** and raises without it.
- `SessionId` is a visible string argument for several buckets per user. Register
  `mcp.add_provider(SessionProvider())`, which adds `create_session` and `end_session`
  tools; resolve with `await get_session(session_id)` from
  `fastmcp.server.dependencies`. Unknown or foreign ids raise.
- `Session` methods: `await get/set/delete/clear`; values must be JSON-serializable.
- **Without auth a session id is a bearer token**: whoever holds it can use it. Fine for a
  personal server, never a tenant boundary. Expiry belongs to the store (FastMCP writes no
  TTL); wrap the store to add one.

## Logging to the client

```python
await ctx.info(f"Processing {len(rows)} rows", extra={"batch": batch_id})
```

- Levels: `debug`, `info`, `warning`, `error` (plus `ctx.log(level=...)` for the others).
  `extra=` sends structured fields.
- These go **to the MCP client**, not to your server logs. For server-side logging use
  `logging` or `fastmcp.utilities.logging.get_logger()`. Client-bound messages are also
  mirrored at `DEBUG` on the `fastmcp.server.context.to_client` logger.
- Floor: `FastMCP(client_log_level="warning")` or `FASTMCP_CLIENT_LOG_LEVEL` drops lower
  levels before sending. Handshake clients may override per session with
  `logging/setLevel`; modern clients cannot and filter on their side. With no floor, every
  level is sent.
- Works on both eras: a log is a notification, not a request the client must answer.
- **Deprecated in the 2026-07-28 spec** (SEP-2577): on a modern connection fastmcp 4.2.9 still
  sends the message but emits `MCPDeprecationWarning` ("The logging capability is deprecated").
  Don't build features that depend on clients showing these logs; prefer progress messages or
  the tool result. (Observed running fastmcp 4.2.9; the logging page doesn't say so yet.)

## Progress

```python
for i, item in enumerate(items):
    await ctx.report_progress(progress=i, total=len(items), message=f"Processing {item}")
```

- `total` optional (omit for open-ended counts); `message` optional.
- **Client requirement:** the request must carry a `progressToken`. Without one the call is
  a silent no-op, not an error, so progress code is always safe to leave in.
- Inside a background task the update is stored on the task, and the client reads it from
  the task's status.
- Split multi-stage work into ranges of one total (validation 0-25, export 25-60, ...).

## Elicitation: asking the user for input

### Handshake era: `ctx.elicit()`

```python
from dataclasses import dataclass

@dataclass
class Booking:
    city: str
    nights: int

@mcp.tool
async def book(ctx: Context) -> str:
    result = await ctx.elicit("Where and how long?", response_type=Booking)
    if result.action == "accept":
        return f"Booked {result.data.nights} nights in {result.data.city}"
    return "Not booked" if result.action == "decline" else "Cancelled"
```

| `response_type` | Client sees | `result.data` |
|---|---|---|
| `str`, `int`, `bool` | one wrapped `value` field | the scalar |
| `["low", "high"]`, `Literal[...]`, `Enum` | single choice | the string / enum member |
| `[["a", "b"]]`, `list[Enum]` | multi-select (2.14+) | list |
| `{"low": {"title": "Low"}, ...}` (wrap in a list for multi) | titled choices | the key |
| dataclass, `TypedDict`, Pydantic model | a form; flat fields only | the object |

- `action` is `"accept"`, `"decline"` or `"cancel"`; `data` exists only on accept.
  `AcceptedElicitation`, `DeclinedElicitation` and `CancelledElicitation` from
  `fastmcp.server.elicitation` support `match`.
- `response_type` is **required**. For a yes/no ask for `bool`; an empty schema can render
  as a blank, useless form.
- The spec allows only flat objects of string, number, boolean and enum fields. Defaults
  via `Field(default=...)` pre-fill the form and make the field optional.
- `response_title=` / `response_description=` (3.3.0+) relabel the wrapped `value` field
  (VS Code shows "Value" otherwise); passing them with a model type raises `TypeError`.
- **Requires** a client elicitation handler; without one `ctx.elicit()` raises. It also
  raises inside a background task and on a modern connection.

### Modern era: return `InputRequiredResult` (4.0+)

The stateless protocol has no channel for a server-initiated request, so the handler
**returns** its question. The call completes, the client gets the answer, and then re-sends
the **same** request with the answers attached. The handler runs again from the top.

```python
from mcp.types import InputRequiredResult, ElicitRequest, ElicitRequestFormParams

def ask(key: str, message: str, field: str, state: str | None = None) -> InputRequiredResult:
    schema = {"type": "object", "properties": {field: {"type": "string"}}, "required": [field]}
    return InputRequiredResult(
        result_type="input_required",
        input_requests={key: ElicitRequest(
            method="elicitation/create",
            params=ElicitRequestFormParams(message=message, requested_schema=schema))},
        request_state=state,
    )

@mcp.tool
async def book_flight(ctx: Context) -> str | InputRequiredResult:
    answers = ctx.input_responses                    # None on the first round
    if answers is None:
        return ask("dest", "Where to?", "dest")
    if "dest" in answers:
        reply = answers["dest"]
        if reply.action != "accept":                 # decline/cancel arrive as normal answers
            return "Cancelled."
        dest = reply.content["dest"]
        return ask("date", f"When to {dest}?", "date", state=dest)
    return f"Booked {ctx.request_state} on {answers['date'].content['date']}"
```

- Treat the handler as a **guard**: check what is present, ask for what is missing, finish
  when all is there. It keeps nothing in memory between rounds, so it works on serverless
  and load-balanced deployments.
- Always check `.action` before `.content`.
- `request_state` is a small string carried between rounds. FastMCP **seals** it (the client
  cannot read or alter it; tampered, expired or foreign tokens are rejected before your code
  runs). Keep it small; it travels every round.
- **Multi-replica gotcha:** the default sealing key is per process, so a round that lands on
  another replica is rejected. Give every replica the same ring:
  `FastMCP(request_state_security=RequestStateSecurity(keys=[key_bytes]))` with
  `RequestStateSecurity` from `mcp.server.request_state`. Keys are 32+ random bytes;
  `keys[0]` seals, all unseal, so rotate `[old, new]` → `[new, old]` → `[new]`.
- Prompts, resources and templates can return `InputRequiredResult` the same way; the
  client re-issues `prompts/get` or `resources/read`.
- Middleware runs fully on **every** round. An asking round's result is an
  `InputRequiredToolResult` (from `fastmcp.tools`, a `ToolResult` subclass); error
  middleware does not treat it as a failure, and response caching never stores it.
- `fastmcp.Client` drives the loop for `call_tool`, `read_resource` and `get_prompt` using
  its `elicitation_handler`, and stops after `input_required_max_rounds` (default 10).

## Sampling: getting text generated

**Removed in v4:** `ctx.sample()`, `ctx.sample_step()` and `ctx.list_roots()` do not exist
(`AttributeError` on every era), and `FastMCP(sampling_handler=...)` raises `TypeError`.
Servers that must keep the old push-style sampling stay on FastMCP 3.x.

| Option | When | How |
|---|---|---|
| Call a model yourself (recommended) | You need generation | Provider SDK client created once at module scope, awaited inside the tool; your key, your model, your bill |
| Ask the caller's model | Using *their* model or credentials is the point | Return `InputRequiredResult` with a `CreateMessageRequest` in `input_requests`; read a `CreateMessageResult` from `ctx.input_responses` |

```python
from mcp.types import (CreateMessageRequest, CreateMessageRequestParams,
                       CreateMessageResult, InputRequiredResult, SamplingMessage, TextContent)

@mcp.tool
async def ask_caller(question: str, ctx: Context) -> str | InputRequiredResult:
    if ctx.input_responses is None:
        return InputRequiredResult(result_type="input_required", input_requests={
            "answer": CreateMessageRequest(method="sampling/createMessage",
                params=CreateMessageRequestParams(
                    messages=[SamplingMessage(role="user",
                              content=TextContent(type="text", text=question))],
                    max_tokens=100))})
    answer = ctx.input_responses["answer"]
    if isinstance(answer, CreateMessageResult) and isinstance(answer.content, TextContent):
        return answer.content.text
    return "No completion returned."
```

- Modern era only. Each ask costs a full round trip, so a loop of generations is slow; the
  protocol has also deprecated sampling as a feature.
- One `input_requests` map may mix elicitation, sampling and `ListRootsRequest` (answered
  as `ListRootsResult`); the FastMCP client answers each from its `elicitation_handler`,
  `sampling_handler` and `roots`.
- Client-side handlers are unchanged in v4: `Client(sampling_handler=..., roots=...)`.

## Agent feedback (4.2.9)

A ready-made `submit_feedback` tool through which an agent reports a missing capability or
a clumsy workaround (for example, paging through every order for lack of a lookup).

```python
import json
from dataclasses import asdict
from fastmcp.tools.feedback import FeedbackReport, create_feedback_tool

def save(report: FeedbackReport) -> None:
    with open("feedback.jsonl", "a", encoding="utf-8") as f:
        f.write(json.dumps(asdict(report)) + "\n")

mcp.add_tool(create_feedback_tool(handler=save))
```

- `FeedbackReport` fields: `task`, `description`, optional `tool_name`, `suggestion`.
- The handler may be async (send to Slack or a tracker). The tool replies only after the
  handler returns; if it raises, the agent gets a tool error.
- The tool's description asks agents to report once per task and leave out credentials
  and personal data. Still treat reports as untrusted input.
- The docs page carries an "unreleased" badge, but the 4.2.9 changelog lists the tool.

## What each feature needs from the client

| Feature | Client must |
|---|---|
| Logging | nothing; may filter (`logging/setLevel` on handshake era only) |
| Progress | send a `progressToken` (otherwise silently dropped) |
| `ctx.elicit()` | be on the handshake era and have an elicitation handler |
| Guard-pattern input | be on `2026-07-28` and re-issue the request with answers (FastMCP `Client` does) |
| Caller sampling / roots | modern era plus `sampling_handler` / `roots` |
| List-changed notices | open a listen stream (modern) or handle notifications (handshake) |
| `UserSession` / per-session visibility on modern HTTP | be authenticated |

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
