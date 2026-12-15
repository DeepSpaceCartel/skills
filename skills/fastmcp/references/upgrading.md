# Versions and upgrades: FastMCP 1.0 in the SDK, standalone 2.x, 3.x, 4.x

Which "FastMCP" a piece of code is written against, how to tell from the imports, and what
breaks on each upgrade path: standalone 2 to 3, 3 to 4, 4.1 to 4.2, and moving to FastMCP
from the official `mcp` SDK (its bundled FastMCP 1.0, its v2 `MCPServer`, or its low-level
`Server`). Ends with what 4.x added and the FAQ answers that save debugging time.

Sources: https://gofastmcp.com/getting-started/whats-new,
https://gofastmcp.com/getting-started/upgrading/from-fastmcp-4-1,
https://gofastmcp.com/getting-started/upgrading/from-fastmcp-3,
https://gofastmcp.com/getting-started/upgrading/from-fastmcp-2,
https://gofastmcp.com/getting-started/upgrading/from-mcp-sdk-v1,
https://gofastmcp.com/getting-started/upgrading/from-mcp-sdk-v2,
https://gofastmcp.com/getting-started/upgrading/from-low-level-sdk-v1,
https://gofastmcp.com/getting-started/upgrading/from-low-level-sdk-v2,
https://gofastmcp.com/changelog, https://gofastmcp.com/more/faq

## The version story

- **FastMCP 1.0** was contributed into the official MCP Python SDK and shipped there as
  `mcp.server.fastmcp.FastMCP` (SDK v1). It is a snapshot of early FastMCP.
- **Standalone FastMCP** (`pip install fastmcp`, `from fastmcp import FastMCP`) kept going:
  2.x, then 3.0 (changelog date 2026-02-18; repo moved from `jlowin/fastmcp` to
  `PrefectHQ/fastmcp`), then 4.0 (2026-08-31), 4.1 (2026-10-08), 4.2 (2026-11-13).
  Latest: **4.2.9**. A 3.4.x maintenance line still gets fixes alongside 4.x.
- **MCP SDK v2** dropped `mcp.server.fastmcp` and rebuilt the high-level server as
  `MCPServer` (`mcp.server.mcpserver`); it also moved protocol types to the standalone
  `mcp_types` package (re-exported as `mcp.types`) and renamed every model field to
  snake_case in Python. The JSON on the wire stays camelCase.
- **FastMCP 4 is built on SDK v2** and absorbs most of that change for you.
- Packaging: `fastmcp` is a thin wrapper over `fastmcp-slim` at the same version; both give
  `import fastmcp`. `fastmcp-slim[client]` is the client-only install.
- Python: 4.2+ needs **3.11+**; on 3.10 installers stay on 4.1.x.

### Telling which one an example uses

| Signal in the code | It is | Path |
|---|---|---|
| `from mcp.server.fastmcp import FastMCP`, `@mcp.tool()` with parentheses, `FastMCP(..., host=, port=)` | FastMCP 1.0 in SDK v1 (even if the `fastmcp` package is installed) | from MCP SDK v1 |
| `from mcp.server.mcpserver import MCPServer`, `Resolve(...)`, `Elicit[...]` | SDK v2 high-level server | from MCP SDK v2 |
| `from mcp.server import Server`, `@server.list_tools()`, `@server.call_tool()` | low-level SDK v1 | from low-level v1 |
| `Server(...)` with `on_*` callables taking `(ctx, params)` | low-level SDK v2 | from low-level v2 |
| `from fastmcp import FastMCP` plus `FastMCP("x", host=...)`, `get_tools()` returning a dict, `FastMCP.as_proxy`, `PromptMessage` returns, sync `ctx.set_state` | standalone 2.x | 2 to 3, then 3 to 4 |
| `create_proxy`, `mount(namespace=)`, providers, `await ctx.set_state`, `ctx.sample(...)`, `task=True` with no extension, `import httpx` for transports | standalone 3.x | 3 to 4 |
| `httpx2`, `TasksExtension`, `InputRequiredResult`, `ctx.input_responses`, `UserSession`, `mcp_types` imports, `Client(..., mode="legacy")` | standalone 4.x | current |
| `Skill.from_directory`, `fastmcp.skills.provider`, `Annotated[T, Depends(...)]` | 4.2+ | current |

Run `fastmcp version` to see what is installed.

**Import path rule:** new code imports `from fastmcp import FastMCP` (and `Context`,
`Client`, `Skill`, `FastMCPApp`, `ClientGroup` from `fastmcp`). Protocol types come from
`mcp.types` (preferred spelling) or `mcp_types` (same objects), with **snake_case fields**.
Never write `mcp.server.fastmcp` in new code: it does not exist on SDK v2, which FastMCP 4
requires. `fastmcp.types` holds only FastMCP's own types (currently `Textarea`).

## From MCP SDK v1 (FastMCP 1.0)

Usually **one line**: `from mcp.server.fastmcp import FastMCP` becomes
`from fastmcp import FastMCP`. If an unpinned `mcp` just jumped to v2 and you see
`ModuleNotFoundError: No module named 'mcp.server.fastmcp'`, `pip install "mcp<2"` buys time.

What else can bite:

| FastMCP 1.0 | FastMCP 4 |
|---|---|
| `host`, `port`, `log_level`, `debug`, `sse_path`, `message_path`, `streamable_http_path`, `json_response`, `stateless_http` in `FastMCP()` | `run(transport="http", host=..., port=...)` / `http_app(...)`; `TypeError` names the fix |
| `event_store=` | `http_app(event_store=...)` (dropping it silently loses stream resumability) |
| `retry_interval=`, `session_idle_timeout=` | same names on `http_app()` |
| `mount_path=` | `http_app(path=...)` |
| `transport=` | `run(transport=...)`; streamable HTTP is called `"http"` |
| `transport_security=` | `host_origin_protection=`, `allowed_hosts=`, `allowed_origins=` on `http_app()` |
| `warn_on_duplicate_*` | one `on_duplicate=` |
| `dependencies=[...]` | a `fastmcp.json` file |
| `token_verifier=`, `auth_server_provider=`, `auth=AuthSettings(...)` | one `auth=` provider: `JWTVerifier`, `RemoteAuthProvider`, `OAuthProxy` or a named provider |
| `ctx.log(level, msg)` | `ctx.log(msg, level=...)` |
| `ctx.elicit(msg, schema=M)` | `ctx.elicit(msg, response_type=M)` |
| `ctx.read_resource(uri)` iterated | returns `ResourceResult`; read `.contents` |
| prompts returning `PromptMessage` or `{"role", "content"}` dicts | return a `str` or `fastmcp.prompts.Message` |
| `TextContent` wrappers on tool results | return the plain value; images via `fastmcp.utilities.types.Image` |
| `stdio_server()` boilerplate | `mcp.run()` |

Unchanged: `name`, `instructions`, `website_url`, `icons`, `tools`, `lifespan`;
`ctx.info/debug/warning/error`, `report_progress`, `request_id`, `client_id`. Check the
result with `fastmcp inspect server.py`.

## From MCP SDK v2 (`MCPServer`)

Mostly renames; `mcp_types` imports stay as they are.

| SDK v2 | FastMCP 4 |
|---|---|
| `MCPServer`, `Context` from `mcp.server.mcpserver` | `FastMCP`, `Context` from `fastmcp` |
| `Image`, `Audio` | `fastmcp.utilities.types` |
| `@server.tool()`, `@server.prompt()`, `@server.completion()` | `@mcp.tool`, `@mcp.prompt`, `@mcp.completion` (called form also works) |
| `run(transport="streamable-http")`, `streamable_http_app()`, `sse_app()` | `run(transport="http")`, `http_app()`, `http_app(transport="sse")` |
| `ctx.mcp_server`, `ctx.headers`, `ctx.protocol_version` | `ctx.fastmcp`, `get_http_headers()` (`fastmcp.server.dependencies`), `ctx.request_context.protocol_version` |
| `ctx.notify_*_changed()` | `ctx.send_notification(...)`; list-changed is automatic on visibility changes |
| `ctx.elicit_url` | `ctx.session.elicit_url(...)` (not `ctx.elicit`) |
| `ctx.info(data)` with any JSON | `ctx.info(message: str)` |
| `cache_hints=` | `cache_ttl=`, `cache_scope=` |
| `extensions=[...]` | `mcp.add_extension(...)` |
| `middleware=[ServerMiddleware]` | `middleware=[Middleware]` (different base class) |
| `resources=[...]` in the constructor | `@mcp.resource` / `mcp.add_resource()` (dropping it silently drops them) |
| `subscriptions=` bus | no equivalent |
| `Annotated[T, Resolve(fn)]` returning `Elicit`, `Sample`, `ListRoots` | no resolvers: `ctx.elicit()` on handshake connections, the guard pattern (`InputRequiredResult`) on modern ones |

- FastMCP schemas set `"additionalProperties": false` and enforce it: a caller sending
  extra keys that `MCPServer` ignored now gets an error.
- `ctx.close_standalone_sse_stream` has no public counterpart.

## From the low-level `Server` (v1 or v2)

This is a rewrite in which most code is deleted: the `list_tools`/`call_tool` pair and its
`if name == ...` dispatch become one `@mcp.tool` per branch; hand-written JSON Schema
comes from type hints (`str`, `float`, `int`, `bool`, `list[str]`, `dict`, optional =
`T | None = None`); `TextContent` and result wrappers become plain return values;
`list_resources` / `read_resource` become `@mcp.resource("scheme://{param}")`;
`list_prompts` / `get_prompt` become `@mcp.prompt`; `server.request_context.session`
logging becomes `ctx.info()`. Keep `lifespan=` (read it via `ctx.lifespan_context`).
`ctx.meta` and the protocol version live on `ctx.request_context`; low-level
`on_set_logging_level`, `on_progress`, `on_roots_list_changed` and `on_ping` have no direct
FastMCP surface. On SDK v1 the break shows as
`AttributeError: 'Server' object has no attribute 'list_tools'`.

## FastMCP 2 to 3

Do this hop fully before going to 4 (pin `fastmcp>=3,<4`, then follow the 3-to-4 section).

| 2.x | 3.x |
|---|---|
| transport kwargs in `FastMCP()` | `run()` / `run_http_async()` / `http_app()` or `FASTMCP_*` env; `message_path` only via `FASTMCP_MESSAGE_PATH` |
| `on_duplicate_tools/_resources/_prompts` | `on_duplicate=` |
| `tool_serializer=` | return a `ToolResult` |
| `include_tags` / `exclude_tags` | `mcp.enable(tags=..., only=True)` / `mcp.disable(tags=...)` |
| `tool_transformations=` | `mcp.add_transform(ToolTransform(...))` |
| `tool.enable()` / `tool.disable()` | `mcp.disable(names={...}, components={"tool"})` (component methods raise) |
| `get_tools()` etc. returning dicts | `list_tools()` etc. returning lists |
| `ctx.set_state` / `get_state` sync | `await`; JSON-serializable unless `serializable=False` (then request-scoped) |
| mounted servers sharing state | separate stores: pass one `session_state_store` to both |
| `PromptMessage` / role dicts from prompts | `Message("text")`, `Message("...", role="assistant")` |
| auth providers reading `FASTMCP_SERVER_AUTH_*` | pass `client_id` / `client_secret` explicitly |
| `WSTransport` | `StreamableHttpTransport` |
| OpenAPI `timeout=` | set it on the HTTP client |
| `meta["_fastmcp"]`, `include_fastmcp_meta` | `meta["fastmcp"]`, always present |
| `FASTMCP_SHOW_CLI_BANNER` | `FASTMCP_SHOW_SERVER_BANNER` |
| decorators return a `FunctionTool` | decorators return your function; get the object with `await mcp.get_tool("name")` |
| default OAuth client storage `DiskStore` | `FileTreeStore` (diskcache CVE-2025-69872); clients re-register once |
| background tasks built in | `pip install "fastmcp[tasks]"` |

From 2.14 and earlier: `BearerAuthProvider` is `JWTVerifier`; `Context.get_http_request()`
is `get_http_request()`; `from fastmcp import Image` is `fastmcp.utilities.types.Image`;
`FastMCPProxy(client=...)` takes `client_factory=`; `output_schema=False` is `None`.
2.13 made the OAuth proxy mint its own JWTs: production needs `jwt_signing_key` and a
persistent `client_storage`.

## FastMCP 3 to 4

Most 3.x servers run unchanged. Install `fastmcp>=4`. Ordered by how likely each is to hurt:

1. **Environment floors.** `pydantic>=2.12`; Starlette `>=1.0.1`, so FastAPI `>=0.133.0`;
   Pydantic AI `pydantic-ai-slim>=2.45`.
2. **`ctx.elicit()` raises on modern connections**, and `Client` now defaults to
   `mode="auto"`, which negotiates the sessionless `2026-07-28` protocol against a FastMCP
   server. Fix: rewrite as a guard tool that *returns* `InputRequiredResult` and reads
   `ctx.input_responses` next round; or branch on `ctx.request_context.protocol_version`; or
   keep clients on `Client(..., mode="legacy")`. `ctx.elicit()` now also requires
   `response_type` (`bool` for a yes/no).
3. **`ctx.sample()`, `ctx.sample_step()`, `ctx.list_roots()` are removed** on every era,
   as are `FastMCP(sampling_handler=...)` and `sampling_handler_behavior=`. Call an LLM
   from the server with your own key, or ask through the guard pattern; take paths as tool
   arguments instead of roots. A server whose whole point is using the caller's model is
   told to stay on 3.x. Client-side `sampling_handler=` and `roots=` are unaffected.
4. **httpx became httpx2** everywhere. Custom `httpx_client_factory`, `httpx.Auth` or
   clients passed to transports, `OAuth` or `from_openapi` must be httpx2. **Silent trap:**
   `except httpx.ConnectError` around FastMCP calls still imports (httpx is usually still
   installed by something else) but never matches. Grep `except httpx.`. TLS now uses the OS
   trust store; loggers are `httpx2` / `httpcore2.*`.
5. **Background tasks are an extension.** `pip install "fastmcp[tasks]"` and
   `mcp.add_extension(TasksExtension())` (from `fastmcp_tasks`), or a `task=True` tool stops
   the server at startup. `task=` is tools-only. Client: plain `call_tool` polls for you;
   `call_tool_task(client, ...)` (from `fastmcp_tasks`) returns a handle;
   `call_tool(..., task=True)` raises. Tasks exist only on modern connections.
6. **`McpError` construction**: `McpError(code=..., message=..., data=...)`, not
   `McpError(ErrorData(...))`. Catching and `err.error.code` are unchanged.
7. **Modern-era behaviour**: `Middleware.on_initialize` never runs; `ctx.set_state` does not
   survive to the next call (use `UserSession` / session state); `client.ping()` and
   `client.set_logging_level()` raise; middleware `on_message` now also sees notifications
   and requests that fail validation.
8. **Smaller behaviour changes**: resource templates refuse `..`, absolute paths and null
   bytes (exempt via `ResourceSecurity(exempt_params={...})` or `security=None`);
   resource-not-found is `-32602`, not `-32002`; an OAuth server whose `issuer_url` differs
   from `base_url` makes every client re-authorize once (refresh tokens don't carry over).
9. **camelCase reads** (`tool.inputSchema`, `result.isError`) still work through a bridge
   but warn. Set `fastmcp.settings.mcp_camelcase_compat = False`
   (`FASTMCP_MCP_CAMELCASE_COMPAT=false`) in CI to turn every leftover into an error.
10. **`Client("server.py")`** warns; pass `Path("server.py")` or a `StdioTransport`.
    Strings will mean URLs only in FastMCP 5.

Removed outright in 4.0 (each fails at import or call):

| Removed | Use |
|---|---|
| `FastMCP.as_proxy(x)` | `create_proxy(x)` from `fastmcp.server` (keyword is `target=`) |
| `mcp.import_server(sub)` | `mcp.mount(sub)`, but **not equivalent**: mount is live and runs the child's lifespan and middleware; import was a frozen copy |
| `mount(prefix=)`, `mount(as_proxy=True)` | `mount(namespace=)`; mount a `create_proxy(child)` |
| `add_tool_transformation` | `add_transform(ToolTransform({...}))` |
| `mcp.remove_tool(name)` | `mcp.local_provider.remove_tool(name)` (raises `KeyError`, not `NotFoundError`) |
| tool `serializer=`, `exclude_args=` | return `ToolResult`; inject with a `Depends(...)` default |
| `FASTMCP_DECORATOR_MODE` | gone; decorators always return the function |
| `StreamableHttpTransport(sse_read_timeout=)` | `Client(..., timeout=...)` |
| `fastmcp.server.proxy`, `fastmcp.server.openapi`, `FastMCPOpenAPI` | `fastmcp.server.providers.proxy`, `OpenAPIProvider` in `fastmcp.server.providers.openapi` |
| `fastmcp.server.apps` / `.app` | `fastmcp.apps`, or `FastMCPApp` from `fastmcp` |
| `fastmcp.tools.tool`, `fastmcp.resources.resource`, `fastmcp.prompts.prompt` | `fastmcp.tools`, `fastmcp.resources`, `fastmcp.prompts` (function variants in `*.function_tool` etc.) |
| `fastmcp.server.auth.authorization` | `fastmcp.server.auth` (`require_scopes`, `require_roles`, `AuthContext`, ...) |
| `fastmcp.server.tasks.TaskConfig`, `CurrentDocket` / `CurrentWorker` | `fastmcp.utilities.tasks`, `fastmcp_tasks.dependencies` |
| `CachableToolResult` and siblings | `CacheableToolResult` (no alias) |
| `PromptToolMiddleware`, `ResourceToolMiddleware` | `PromptsAsTools`, `ResourcesAsTools` transforms |
| `OpenAISamplingHandler` (experimental path) | `fastmcp.client.sampling.handlers.openai` |

The upgrade page carries a ready-made LLM prompt and an executable checklist
(`tests/test_upgrade_from_v3.py` in the repo).

## FastMCP 4.1 to 4.2

- **Python 3.11+.** Pin `fastmcp<4.2` to stay on 3.10.
- **Skills API moved** to `fastmcp.skills`; the 4.1 providers in
  `fastmcp.server.providers.skills` and helpers in `fastmcp.utilities.skills` warn now and
  are **removed in 4.3**.

| 4.1 | 4.2 |
|---|---|
| `SkillsDirectoryProvider(root)` (old module) | same name from `fastmcp.skills.provider` (stricter: frontmatter name must match the folder) |
| `ClaudeSkillsProvider()` and other presets | `SkillsDirectoryProvider(Path.home() / ".claude" / "skills")` |
| `SkillProvider(path)` | `SkillCatalogProvider([Skill.from_directory(path)])` |
| `list_skills(client)` | `client.list_skills()` |
| `get_skill_manifest(client, name)` | `client.get_skill(uri)` |
| `download_skill()` / `sync_skills()` | `client.read_skill(uri)` then `skill.to_directory(path)` |
| `Skill` (wire model) | `MCPSkill`; `Skill` is now the authoring class |

Start once on 4.2 with the old provider: its warnings list every folder the new one would
refuse. Annotated dependencies are optional; mixing `Annotated[..., Depends()]` with a
`Depends()` default on one parameter raises `TypeError`.

## What 4.x added

- **Two protocol eras from one server**: handshake revisions `2024-11-05` through
  `2025-11-25` and the sessionless `2026-07-28`, negotiated per connection. No sticky
  sessions needed for modern clients. `client.protocol_version`, `server_info`,
  `server_capabilities`, `instructions` work the same on both.
- **Interactive tools** via the guard pattern (`InputRequiredResult`,
  `ctx.input_responses`); multi-replica deployments share one
  `RequestStateSecurity(keys=[...])` key of 32+ bytes.
- **Session state** keyed to the authenticated user: a `UserSession` parameter; `SessionId`
  plus `mcp.add_provider(SessionProvider())` for several buckets per user; pass a shared
  `session_state_store` for restarts and replicas.
- **Extensions**: `mcp.add_extension(...)`, `Client(extensions=...)`; tasks
  (`fastmcp[tasks]`) and events (`fastmcp[events]`, package `fastmcp_events`) ship this way.
- **Completions** with `@mcp.completion`; **`ClientGroup`** for many servers without a
  proxy; **response caching** with `FastMCP(cache_ttl=..., cache_scope=...)`;
  gateway routing headers on modern HTTP requests.
- **Identity**: `IdentityAssertion` on `OAuthProxy` (beta), `require_roles(extract=...)`,
  `InsufficientScopeError` step-up, `ClientCredentialsOAuthProvider` for machine clients.
- 4.2: **skills over MCP** (`Skill`, `SkillCatalogProvider`, `SkillsDirectoryProvider`,
  `SkillManifestProvider`, `client.read_skill()`, `fastmcp list --skills`) and
  `Annotated[T, Depends(...)]` plus `CallArgument`.
- Patch releases worth knowing: 4.2.5 turned on `subscriptions/listen` streams by default
  (`FASTMCP_ENABLE_SUBSCRIPTIONS_LISTEN=false` to disable on serverless hosts) and
  tightened CIMD scopes and redirect matching; 4.2.6 dropped `authlib` from the install and
  moved events to `fastmcp-events`; 4.2.7 renamed `DocketEventLog` to `RedisEventLog`;
  4.2.8 stopped authenticated proxies forwarding the caller's `Authorization` header;
  4.2.9 added the loopback Host/Origin guard (421) and `AuthplaneAuthProvider`.

## FAQ items worth knowing

- **Protocol shows `2026-07-28` where 3.x showed `2025-11-25`**: expected, `mode="auto"`.
  SSE always lands on the handshake era. A multi-server config with any legacy backend
  drops the whole set to the handshake era.
- **When to pin `mode="legacy"`**: you need `ping()`, `transport.get_session_id()`,
  handshake-era server push, or the old `initialize` result. A registered
  `sampling_handler`, `roots=` or `elicitation_handler` is not a reason: those answer
  guard-pattern requests on modern connections too.
- **Why `ctx.info()` still works**: logging and progress are notifications, which ride the
  open response; sampling and roots were server-to-client requests, which the modern
  protocol removed. The SDK's `MCPDeprecationWarning` about the logging capability is
  harmless.
- **`set_logging_level()` raises** on modern connections: filter in the client's
  `log_handler`; the server's `client_log_level` is the real floor.
- **`on_initialize` never runs**: move once-per-process work to the lifespan and per-request
  checks to `on_request` or operation hooks.
- **Unauthenticated sessions share one namespace**: a `SessionId` then works as a bearer
  capability. `UserSession` requires auth.
- **`TaskConfig(mode="required")`** fails on legacy clients; `task=True` (optional) runs
  synchronously there.
- **`import fastmcp` broken after a pip upgrade from 3.2 or older to 3.3+**:
  `pip install --force-reinstall fastmcp`.
- Conformance: FastMCP runs the official MCP conformance suite in CI; known gaps are listed
  in `tests/conformance/expected-failures.yml`.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
