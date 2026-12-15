# Deployment and the `fastmcp` CLI: transports, HTTP apps, fastmcp.json, settings

How a FastMCP server gets onto a transport: `run()` and its options, the ASGI app from
`http_app()` and mounting it in Starlette or FastAPI, scaling and reverse-proxy settings,
the `fastmcp.json` project file, `FASTMCP_*` environment settings, FastMCP Gateway (the
hosted platform), the sandboxed-agent pattern, and the `fastmcp` command line. Who may call
the server is in auth.md.

Sources: https://gofastmcp.com/deployment/running-server,
https://gofastmcp.com/deployment/http,
https://gofastmcp.com/deployment/server-configuration,
https://gofastmcp.com/deployment/fastmcp-gateway,
https://gofastmcp.com/deployment/sandboxed-agents,
https://gofastmcp.com/more/settings,
https://gofastmcp.com/cli/overview,
https://gofastmcp.com/cli/running,
https://gofastmcp.com/cli/install-mcp,
https://gofastmcp.com/cli/inspecting,
https://gofastmcp.com/cli/client,
https://gofastmcp.com/cli/generate-cli,
https://gofastmcp.com/cli/auth

## Transports

| Transport | `transport=` | Use when | Notes |
|---|---|---|---|
| stdio (default) | `"stdio"` | a desktop client or CLI launches the server as a child process | one process per client session; no auth; the client owns the lifecycle |
| Streamable HTTP | `"http"` (alias `"streamable-http"`) | anything over a network, several clients, remote hosting | endpoint `/mcp` by default; the recommended network transport |
| SSE (legacy) | `"sse"` | only for old clients that never moved to Streamable HTTP | endpoint `/sse`, messages at `/messages/`; no auto-reload; don't start new work on it |

Rules:

- Put `mcp.run()` under `if __name__ == "__main__":`. `fastmcp run` and the Inspector
  **ignore that block**: setup placed there never runs under the CLI. Use a factory
  function instead (below).
- `run()` starts its own event loop. Inside async code call `await mcp.run_async(...)`;
  calling `run()` there fails with an event-loop-already-running error. Both take the same
  arguments.
- `mcp.run(log_level="DEBUG")` is the supported way to turn on debug logs from your own
  entry point, on any transport.

## `run()` / `run_async()` options

`run(transport=None, show_banner=None, **transport_kwargs)`. With HTTP transports the
keyword arguments go to `run_http_async`:

| Option | Default | Meaning |
|---|---|---|
| `host` | `127.0.0.1` (`FASTMCP_HOST`) | bind address; `0.0.0.0` for all interfaces |
| `port` | `8000` (`FASTMCP_PORT`) | bind port |
| `path` | `/mcp` (SSE: `/sse`) | endpoint path |
| `log_level` | settings | server log level |
| `stateless_http` (alias `stateless`) | `False` | no server-side sessions; for replicas and serverless |
| `json_response` | `False` | JSON responses instead of SSE streams |
| `middleware` | `None` | list of Starlette `Middleware` |
| `host_origin_protection`, `allowed_hosts`, `allowed_origins` | see below | Host/Origin request guard |
| `uvicorn_config` | `None` | extra Uvicorn settings, e.g. `{"root_path": "/api"}` |
| `sockets` | `None` | pre-bound sockets for Uvicorn |
| `show_banner` | `True` (`FASTMCP_SHOW_SERVER_BANNER`) | startup banner |

`http_app()` accepts most of these plus options `run()` does **not** take:
`event_store`, `retry_interval`, `session_idle_timeout`, `max_request_body_size`,
`transport` (`"http"`/`"streamable-http"`/`"sse"`). If you need them, serve the ASGI app.

## Serving over HTTP

**Direct:** `mcp.run(transport="http", host="0.0.0.0", port=8000)` and connect to
`http://<host>:8000/mcp`. Fine for a single process.

**ASGI app** (production: workers, middleware, embedding):

```python
# app.py
from fastmcp import FastMCP

mcp = FastMCP("My Server")
app = mcp.http_app()            # or mcp.http_app(path="/api/mcp")
```

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --workers 4
```

Settings that bite in production:

- **Several workers or replicas need `stateless_http=True`** (or
  `FASTMCP_STATELESS_HTTP=true`, or `--stateless`). Sessions live in one process's memory;
  sticky sessions don't help because common clients (Cursor, Claude Code) don't send cookies
  back. Stateless mode loses the session back-channel that handshake-era server-initiated
  requests such as elicitation use.
- **Idle sessions** are dropped after `FASTMCP_HTTP_SESSION_IDLE_TIMEOUT` (`"auto"`: the
  SDK default, 30 min on MCP SDK 2.2). That SDK caps stateful sessions at 10,000;
  disabling the timeout means clients must close sessions themselves.
- **Body size:** requests over 4 MiB get a `413` (about 3 MiB of base64 file data). Raise
  with `http_app(max_request_body_size=...)` and raise nginx `client_max_body_size` too.
- **Host/Origin guard** (DNS-rebinding protection; not CORS): when unset, `run()` on a
  loopback host uses `"auto"` (on), while `http_app()` and non-loopback hosts use `False`.
  Behind a public hostname turn it on explicitly:
  `http_app(host_origin_protection=True, allowed_hosts=["mcp.example.com"],
  allowed_origins=["https://app.example.com"])`. A loopback server behind a reverse proxy
  that forwards the public `Host` needs `allowed_hosts` (or the guard off).
- **CORS** only for JavaScript that talks to the server straight from a browser (the
  Inspector, your own web client), not for Claude or ChatGPT. Allow headers
  `mcp-protocol-version`, `mcp-session-id`, `mcp-method`, `mcp-name`, `Authorization`,
  `Content-Type` (plus any `Mcp-Param-*`), expose `mcp-session-id`, and name exact origins.
  The guard runs first, so list browser origins in `allowed_origins` as well.
- **Long tools behind proxies:** pass an `EventStore` (`from fastmcp.server.event_store
  import EventStore`) as `http_app(event_store=..., retry_interval=2000)` and call
  `await ctx.close_sse_stream()` in the tool; the client reconnects with `Last-Event-ID`
  and missed events are replayed. With several instances give the store a shared backend
  (`EventStore(storage=RedisStore(...), max_events_per_stream=100, ttl=3600)`).
- **Gateway routing headers** (`2026-07-28` protocol only): clients send `Mcp-Method`,
  `Mcp-Name`, and `Mcp-Param-<token>` for parameters annotated with
  `Field(json_schema_extra={"x-mcp-header": "Tenant"})` (string, integer and boolean only).
  Older clients send none, so route on them only with a fallback, and treat them as hints.
- **Health checks:** `@mcp.custom_route("/health", methods=["GET"])` with an async Starlette
  handler. Custom routes sit at the root next to `/mcp` and are never behind auth.

### Mounting in Starlette or FastAPI

```python
from fastapi import FastAPI
from fastmcp import FastMCP

mcp = FastMCP("API Tools")
mcp_app = mcp.http_app(path="/")
api = FastAPI(lifespan=mcp_app.lifespan)   # required
api.mount("/mcp", mcp_app)
```

- **Always hand the MCP app's `lifespan` to the outer app.** Nested lifespans don't run,
  so without it the session manager never starts and requests fail. Same for Starlette:
  `Starlette(routes=[Mount("/mcp-server", app=mcp_app)], lifespan=mcp_app.lifespan)`; the
  endpoint is then `/mcp-server/mcp`. Nested mounts concatenate the same way.
- **OAuth-protected app under a prefix:** discovery routes must live at the domain root.

```python
auth = GitHubProvider(client_id=..., client_secret=..., base_url="http://localhost:8000/api")
mcp = FastMCP("Protected", auth=auth)
mcp_app = mcp.http_app(path="/mcp")
app = Starlette(
    routes=[*auth.get_well_known_routes(mcp_path="/mcp"), Mount("/api", app=mcp_app)],
    lifespan=mcp_app.lifespan,
)
```

  The prefix goes in `base_url` only, never also in the MCP path (that yields
  `/api/api/mcp`): `base_url` + MCP path must equal the public MCP URL. Discovery then
  appears at `/.well-known/oauth-authorization-server/api` and
  `/.well-known/oauth-protected-resource/api/mcp`. Set `issuer_url` to the root only to
  share one discovery endpoint between servers. Layered CORS middleware can 404 the
  `.well-known` or OPTIONS routes; keep app CORS on a separate sub-app.

### Behind nginx

The Streamable HTTP responses are SSE streams, so: `proxy_buffering off`, `proxy_cache
off`, `proxy_http_version 1.1`, `proxy_set_header Connection ''`, forward `Host`,
`X-Forwarded-For` and `X-Forwarded-Proto`, and raise `proxy_read_timeout` /
`proxy_send_timeout` well past the 60 s default (300 s or your longest tool). Buffering
left on is the classic cause of clients that connect but never receive results. For a
subpath (`location /api/ { proxy_pass http://127.0.0.1:8000/; }`) the trailing slashes
strip the prefix; set Uvicorn `root_path` to it only for the legacy SSE transport, and
only when the proxy strips it.

## `fastmcp.json`

A declarative project file read by `run`, `dev inspector`, `inspect` and `install`. Only
`source` is required; parsed as strict JSON (no comments, no trailing commas).

```json
{
  "$schema": "https://gofastmcp.com/public/schemas/fastmcp.json/v1.json",
  "source": {"type": "filesystem", "path": "server.py", "entrypoint": "mcp"},
  "environment": {"type": "uv", "python": ">=3.11", "dependencies": ["pandas"], "editable": ["."]},
  "deployment": {
    "transport": "http", "host": "0.0.0.0", "port": 8000, "path": "/mcp",
    "log_level": "INFO",
    "env": {"API_URL": "https://api.${ENVIRONMENT}.example.com"},
    "cwd": ".", "args": ["--config", "server-config.json"]
  }
}
```

| Section | Keys | Notes |
|---|---|---|
| `source` | `type` (`"filesystem"`), `path`, `entrypoint` | paths relative to the file; without `entrypoint` looks for `mcp`, `server`, `app`; an entrypoint may be a no-argument factory |
| `environment` | `type` (`"uv"`), `python`, `dependencies`, `requirements`, `project`, `editable` | any of these makes FastMCP build an isolated uv environment |
| `deployment` | `transport`, `host`, `port`, `path`, `log_level`, `env`, `cwd`, `args` | `${VAR}` in `env` is filled from the environment at start; unknown names stay literal |

- `fastmcp run` with no argument picks up a file named exactly `fastmcp.json` in the
  current directory; any other name (`prod.fastmcp.json`) must be passed. `install` always
  needs the path.
- Command-line flags override the file (`--port 8080`, `--transport http`, `--with x`).
- `--skip-env` when already inside a suitable environment (venv, container, CI);
  `--skip-source` has no effect on filesystem sources.
- `fastmcp project prepare fastmcp.json --output-dir ./env` pre-builds the environment
  (pyproject, `.venv`, `uv.lock`); then `fastmcp run fastmcp.json --project ./env` starts
  fast.
- Don't put real secrets in `env`; use `${VAR}` and supply them at run time.

## Settings (`FASTMCP_*`)

pydantic-settings, read from the environment and a `.env` file (`FASTMCP_ENV_FILE` picks
another file and must itself be a real environment variable).

| Variable | Default | Effect |
|---|---|---|
| `FASTMCP_TRANSPORT` | `stdio` | default transport for `run()` |
| `FASTMCP_HOST` / `FASTMCP_PORT` | `127.0.0.1` / `8000` | bind address |
| `FASTMCP_STREAMABLE_HTTP_PATH` | `/mcp` | HTTP endpoint path |
| `FASTMCP_SSE_PATH` / `FASTMCP_MESSAGE_PATH` | `/sse` / `/messages/` | legacy SSE paths |
| `FASTMCP_STATELESS_HTTP` | `false` | stateless HTTP |
| `FASTMCP_JSON_RESPONSE` | `false` | JSON instead of SSE responses |
| `FASTMCP_HTTP_HOST_ORIGIN_PROTECTION` | unset | `true`, `false` or `auto` |
| `FASTMCP_HTTP_ALLOWED_HOSTS` / `FASTMCP_HTTP_ALLOWED_ORIGINS` | `null` | JSON arrays, e.g. `'["mcp.example.com"]'` |
| `FASTMCP_HTTP_SESSION_IDLE_TIMEOUT` | `auto` | seconds, `auto` or `none` |
| `FASTMCP_DEBUG` | `false` | tracebacks in HTTP error responses; never in production |
| `FASTMCP_LOG_LEVEL` / `FASTMCP_LOG_ENABLED` | `INFO` / `true` | FastMCP's own logging |
| `FASTMCP_ENABLE_RICH_LOGGING` | `true` | `false` for plain logging (log collectors) |
| `FASTMCP_CLIENT_LOG_LEVEL` | unset | minimum level of `ctx.log()` messages sent to clients |
| `FASTMCP_MASK_ERROR_DETAILS` | `false` | only explicit `ToolError`/`ResourceError`/`PromptError` text reaches clients |
| `FASTMCP_STRICT_INPUT_VALIDATION` | `false` | reject instead of coercing `"10"` to `10` |
| `FASTMCP_SHOW_SERVER_BANNER` | `true` | banner (also `--no-banner`) |
| `FASTMCP_CHECK_FOR_UPDATES` | `stable` | `prerelease` or `off` |
| `FASTMCP_OAUTH_ENCRYPTION_KEY` | unset | Fernet key: CLI keeps OAuth tokens encrypted on disk |
| `FASTMCP_HOME` | platform data dir | where FastMCP keeps its data |
| `FASTMCP_TELEMETRY_MODE` | `native` | `propagation_only` or `off` |
| `FASTMCP_SSRF_TRUST_PROXY` | `false` | send auth metadata/JWKS fetches via `HTTPS_PROXY`/`ALL_PROXY` |
| `FASTMCP_CLIENT_INIT_TIMEOUT` | unset | client handshake timeout (s) |
| `FASTMCP_TEST_MODE` | `false` | cheaper key derivation for test suites only |

## FastMCP Gateway (hosted)

Prefect's platform for hosting MCP servers (formerly Horizon), free for personal use:
connect a GitHub repo at horizon.prefect.io, give an entrypoint in `fastmcp run` syntax
(`main.py:mcp`) and a `requirements.txt` or `pyproject.toml`, optionally turn on
organisation-only OAuth, and get `https://<name>.fastmcp.app/mcp`. It redeploys on pushes
to `main`, builds previews for PRs, ignores the `__main__` block, and needs both paths set
explicitly for a server in a monorepo subdirectory. Test with its Inspector or ChatMCP;
compose several servers into an Agent. From the CLI: `fastmcp login` (device flow),
`fastmcp whoami`, `fastmcp logout`; agents and CI set `HORIZON_API_KEY` instead (never
written to disk; logout then does nothing). Check the server loads first with
`fastmcp inspect server.py:mcp`.

## Sandboxed agents

When the agent runs in a throwaway container or subprocess, make the FastMCP server the
capability boundary and keep every privileged credential on the server side:

- The sandbox connects over **HTTP** with a **short-lived token scoped to one run, job or
  tenant** (`Client(url, auth=BearerAuth(token))`); the server checks it with a
  `JWTVerifier` and gates tools with `require_scopes` or claim checks.
- **Expose narrow capabilities** (`write_summary`, `publish_review_comment`), not
  `run_sql` or a generic mutate tool. They are easier to authorise and audit.
- Put upstream MCP servers or internal APIs behind a FastMCP proxy rather than handing the
  sandbox their keys.
- A sandbox `mcp.json` holds only the URL; the launcher injects auth. No shared tokens,
  no long-lived keys in the image or environment, no reliance on stdio inheritance.

## CLI

Server specs accepted by most commands: a URL (`http://localhost:8000/mcp`), a file
(`server.py`, `server.py:obj`, `server.py:factory`), `fastmcp.json`, an MCP config with
`mcpServers`, `--command 'npx -y ...'` for any stdio server, or a name already configured
in Claude Desktop, Claude Code, Cursor, Gemini CLI, Goose or `./mcp.json`
(`claude-code:my-server` when ambiguous).

| Command | Purpose | Key flags |
|---|---|---|
| `fastmcp run [spec] [-- args]` | start a server (stdio by default); a URL starts a local proxy to it | `-t/--transport`, `--host`, `-p/--port`, `--path`, `-l/--log-level`, `--stateless`, `--reload`, `--reload-dir`, `--no-banner`, `-m/--module`, `--python`, `--with`, `--with-requirements`, `--project`, `--skip-env`, `--skip-source` |
| `fastmcp dev inspector spec` | run under the MCP Inspector (stdio only), reload on | `--with-editable`, `--with`, `--ui-port`, `--server-port`, `--inspector-version` |
| `fastmcp dev apps spec` | preview Prefab App tools in a browser (`fastmcp[apps]`) | `--mcp-port`, `--dev-port`, `--log-panel` |
| `fastmcp inspect spec` | summary of tools, resources, prompts; local files and `fastmcp.json` only | `-f/--format fastmcp\|mcp`, `-o/--output` |
| `fastmcp install <client> spec` | register a local server with a client | `-n/--name`, `--with`, `--with-editable`, `--with-requirements`, `--python`, `--project`, `--env`, `--env-file`, `--config-path`, `--workspace`, `--copy` |
| `fastmcp list spec` | list tools as signatures | `--resources`, `--prompts`, `--skills`, `--input-schema`, `--output-schema`, `--json`, `--auth` |
| `fastmcp call spec target k=v` | call a tool, read a resource (target has `://`), or `--prompt` | `--input-json`, `--json`, `--timeout`, `--auth` |
| `fastmcp discover` | list servers configured on this machine | `--source claude-desktop\|claude-code\|cursor\|gemini\|goose\|project`, `--json` |
| `fastmcp generate-cli spec [out.py]` | write a typed cyclopts CLI plus `SKILL.md` | `-f` overwrite, `--no-skill` |
| `fastmcp project prepare file` | pre-build a uv environment | `--output-dir` |
| `fastmcp auth cimd create` / `validate URL` | write or check a CIMD document | `--name`, `-r/--redirect-uri`, `--client-id`, `--scope`, `-o` |
| `fastmcp login` / `whoami` / `logout` | FastMCP Gateway account | `--json` |
| `fastmcp version` | version info | `--copy` |

Notes:

- `fastmcp run` uses the current environment unless `--python`, `--with`, `--project` or
  `--with-requirements` is given; then it runs through `uv run`. `--reload` uses stateless
  mode (no handshake-era `ctx.elicit()` over HTTP) and is unavailable for SSE.
- **Install targets:** `claude-code`, `claude-desktop` (edits its config file), `cursor`
  (deeplink, or `--workspace` to write `.cursor/mcp.json`), `gemini-cli`, `goose` (deeplink
  via `uvx`; only `--name`, `--with`, `--python`; no env vars), `mcp-json` (print config),
  `stdio` (print the launch command). The client runs the server in its own uv environment,
  so declare every dependency; `uv` must be on PATH (on macOS `brew install uv` for Claude
  Desktop). Install is for local stdio servers; add remote URLs in the client itself.
- **`call` arguments** are coerced from the tool schema (`limit=5` → int; booleans take
  `true/false`, `yes/no`, `1/0`; arrays and objects as JSON), or pass one JSON object.
  Misspelt tool names get suggestions; failures exit non-zero; elicitation prompts in the
  terminal. `list --json` plus `call --json` lets a shell-only agent use any MCP server.
- **Auth from the CLI:** URL targets try OAuth by default (`--auth oauth`); `--auth none`
  skips it; `--auth <token>` sends a bearer token (no prefix). Tokens are kept in memory
  unless `FASTMCP_OAUTH_ENCRYPTION_KEY` holds a Fernet key, which stores them encrypted
  under `FASTMCP_HOME`. Force legacy SSE with `--transport sse`.
- **`generate-cli`** output is a client that connects on every call; edit `CLIENT_SPEC`
  to point it elsewhere. It needs `fastmcp` installed (`uv run --with fastmcp python cli.py
  call-tool ...`).
- For hosts that want a stdio command for a remote server, use the separate
  `fastmcp-remote` bridge.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
