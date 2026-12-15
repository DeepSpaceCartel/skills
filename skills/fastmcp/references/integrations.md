# Integrations: OpenAPI and FastAPI, MCP hosts, AI SDKs, identity providers

How FastMCP meets the rest of the world: building a server out of an OpenAPI document or a
FastAPI app (and why that should usually be a starting point, not the product), putting a
server into Claude Code, Claude Desktop, Cursor, ChatGPT, Gemini CLI or Goose, calling one
from the Anthropic, OpenAI, Gemini and Pydantic AI SDKs, and which auth provider class goes
with which identity service. Server-side auth concepts (OAuth proxy, remote OAuth, token
verification) live in the auth pages of the FastMCP docs; this file only maps providers.

Sources: https://gofastmcp.com/integrations/openapi,
https://gofastmcp.com/integrations/fastapi,
https://gofastmcp.com/tutorials/rest-api,
https://gofastmcp.com/integrations/mcp-json-configuration,
https://gofastmcp.com/integrations/claude-code,
https://gofastmcp.com/integrations/claude-desktop,
https://gofastmcp.com/integrations/cursor,
https://gofastmcp.com/integrations/chatgpt,
https://gofastmcp.com/integrations/gemini-cli,
https://gofastmcp.com/integrations/goose,
https://gofastmcp.com/integrations/anthropic,
https://gofastmcp.com/integrations/openai,
https://gofastmcp.com/integrations/gemini,
https://gofastmcp.com/integrations/pydantic-ai, and the provider pages under
https://gofastmcp.com/integrations/ (auth0, authkit, authplane, aws-cognito, azure,
descope, discord, eunomia-authorization, github, google, huggingface, keycloak, oci,
permit, propelauth, scalekit, supabase, workos)

## Generated servers: when to use them

- **Rule: generate to prototype, curate to ship.** The FastMCP docs say outright that
  models do markedly better with a small, purpose-built tool set than with an API mirrored
  endpoint by endpoint, and the gap grows with the number of endpoints and parameters.
- Generate when: you need something working today, the API is small, or you want a
  baseline to compare a curated server against.
- Don't ship a generated server when: the API has dozens of endpoints, deep nested
  bodies, pagination the model must drive, or operations that only make sense in sequence.
  Write `@mcp.tool` functions that do one user-level task each (often several API calls).
- Middle ground: generate, then cut it down with `RouteMap(..., mcp_type=MCPType.EXCLUDE)`,
  rename with `mcp_names`, rewrite descriptions in `mcp_component_fn`, and add hand-written
  tools on the same server (a generated server is an ordinary `FastMCP` instance).

## From an OpenAPI document

```python
import httpx2
from fastmcp import FastMCP

client = httpx2.AsyncClient(
    base_url="https://api.example.com",
    headers={"Authorization": "Bearer ..."},   # upstream auth lives on the client
    timeout=30.0,                              # httpx2 default is 5 s of inactivity
)
spec = httpx2.get("https://api.example.com/openapi.json").json()

mcp = FastMCP.from_openapi(openapi_spec=spec, client=client, name="Example API")
```

- The HTTP client is **httpx2** in FastMCP 4, not httpx. An `httpx.AsyncClient` still
  works by duck typing but warns and will be refused later.
- Omit `client` and FastMCP builds one from the spec's first `servers` URL with a 30 s
  timeout.
- Under the hood this is `OpenAPIProvider` (`fastmcp.server.providers.openapi`); use it
  directly to add an API to an existing server:
  `FastMCP("name", providers=[OpenAPIProvider(spec, client)])`.
  `FastMCPOpenAPI` and `fastmcp.server.openapi` are gone in 4.0.

`from_openapi` keywords (from `src/fastmcp/server/server.py`):

| Keyword | Purpose |
|---|---|
| `route_maps` | ordered `RouteMap` list, tried before the default |
| `route_map_fn` | `(route, mcp_type) -> MCPType \| None`, last word on each route |
| `mcp_component_fn` | mutate each generated component in place (return value ignored) |
| `mcp_names` | `{operationId: name}` overrides |
| `tags` | tags added to every component |
| `validate_output` | check responses against the declared schema (default `True`) |
| `forward_client_headers` | `True` (default), `False`, or a list of header names |
| `allow_path_slashes` | let path values carry `/` (e.g. GitLab project paths); default off |
| `mask_error_details` | hide upstream error bodies from callers |

### Route maps

- Default: **every operation becomes a Tool** (since 2.8.0; most clients only use tools).
- A `RouteMap` matches on `methods` (list or `"*"`), `pattern` (regex on the path) and
  `tags` (all must be present; empty set means any), and assigns `mcp_type`:
  `TOOL`, `RESOURCE`, `RESOURCE_TEMPLATE` or `EXCLUDE`. `mcp_tags` adds tags.
- First match wins; your maps run before the default, so you only list exceptions.
- Allow-list pattern: end your list with `RouteMap(mcp_type=MCPType.EXCLUDE)`; nothing
  reaches the default after that.
- `route_map_fn` sees every route, including ones your maps excluded, and can override.

```python
from fastmcp.server.providers.openapi import MCPType, RouteMap

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=client,
    route_maps=[
        RouteMap(pattern=r"^/admin/.*", mcp_type=MCPType.EXCLUDE),
        RouteMap(tags={"internal"}, mcp_type=MCPType.EXCLUDE),
        RouteMap(methods=["GET"], pattern=r".*\{.*\}.*", mcp_type=MCPType.RESOURCE_TEMPLATE),
        RouteMap(methods=["GET"], pattern=r".*", mcp_type=MCPType.RESOURCE),
    ],
)
```

### Names, tags, descriptions

- Name = `operationId` cut at the first `__`; no `operationId` falls back to the summary,
  then method plus path. Names are slugified, capped at 56 characters, de-duplicated with a
  numeric suffix.
- OpenAPI tags show up for clients under `tool.meta["fastmcp"]["tags"]`.
- `mcp_component_fn(route, component)` receives `OpenAPITool`, `OpenAPIResource` or
  `OpenAPIResourceTemplate` (same module) plus the `HTTPRoute` from
  `fastmcp.utilities.openapi`; edit `component.description` / `component.tags` there.

### How arguments become a request

| Location | Behaviour worth knowing |
|---|---|
| unknown arguments | dropped with a warning; with strict input validation the call fails before any request. Exception: a JSON body that allows `additionalProperties` gets them as extra body fields |
| query | `None` is skipped, `""` is sent; arrays follow `style`/`explode`; nested objects inside a query value go as JSON |
| path | required ones must be non-`None`; `.`/`..` segments and slashes (even `%2F`) are refused unless `allow_path_slashes=True` |
| headers | declared header params take the call's value; client headers are added; incoming MCP-request headers are forwarded except `Authorization`, `Cookie`, hop-by-hop and MCP transport headers |
| cookies | form style; nested values rejected; values percent-encoded outside the cookie charset |
| JSON body | pass real JSON types (`True`, not `"true"`); a title-less dict body arrives as one `body` argument; a body name clashing with a parameter renames the parameter `name__query` etc. |
| `allOf` / `discriminator` | flattened into one flat argument list; variant fields all optional, discriminator required |
| multipart | string arrays become repeated fields; objects become JSON parts |

- Keep a secret value (tenant id, API key) out of the model's reach by setting it on the
  HTTP client (`params=`, `headers=`, `cookies=`) **and** leaving it out of the spec you
  pass; anything the spec declares the caller can override.
- Upstream errors reach the caller with status and reason; HTML bodies are dropped, other
  text is cut at 1,000 characters. 429 keeps a "retry later" message.

## From a FastAPI app

```python
from fastmcp import FastMCP

mcp = FastMCP.from_fastapi(
    app=app,                                         # your FastAPI instance
    httpx_client_kwargs={"headers": {"Authorization": "Bearer ..."}},
)
```

- FastAPI is **not** a FastMCP dependency; install it yourself. FastMCP 4 needs Starlette
  1.0.1+, so FastAPI must be **0.133.0 or newer** (older pins fail to resolve).
- Same keywords as `from_openapi` (route maps, names, tags, `forward_client_headers`,
  `allow_path_slashes`) plus `httpx_client_kwargs`; the server name defaults to `app.title`.
- Give routes an explicit `operation_id`: otherwise FastAPI's generated id
  (`get_user_users__user_id__get`) becomes the tool name `get_user_users`.

### Mounting a FastMCP server inside FastAPI (the other direction)

```python
from fastapi import FastAPI
from fastmcp.utilities.lifespan import combine_lifespans

mcp_app = mcp.http_app(path="/")                  # MCP at the mount point itself
app = FastAPI(lifespan=combine_lifespans(app_lifespan, mcp_app.lifespan))
app.mount("/mcp", mcp_app)
```

- **Always hand the MCP app's `lifespan` to FastAPI**; without it the session manager
  never starts. `combine_lifespans` enters in order, exits in reverse.
- URL = mount prefix + `http_app(path=...)`; `mount("/analytics", http_app(path="/mcp"))`
  serves `/analytics/mcp`.
- To serve REST and MCP from one app: `FastAPI(routes=[*mcp_app.routes, *app.routes],
  lifespan=mcp_app.lifespan)`.
- OAuth-protected server: don't add app-wide `CORSMiddleware`; FastMCP handles CORS on its
  OAuth routes, and stacking it breaks `.well-known` and preflight. Mount sub-apps with
  their own middleware instead.
- Test the mounted endpoint in-process: an `httpx2.AsyncClient` with
  `transport=StreamingASGITransport(app)` (from `fastmcp.utilities.asgi_transport`) as the
  `httpx_client_factory` of a `StreamableHttpTransport`, inside `run_asgi_lifespan(app)`.
  Plain `httpx2.ASGITransport` buffers and cannot finish an SSE response.

## MCP hosts

`fastmcp install <host> server.py[:object]` writes the host's config for you; without
`:object` it looks for a server named `mcp`, `server` or `app`. The local hosts all launch
the server over **stdio** through `uv run --with fastmcp fastmcp run <file>`.

| Host | Command | What it does | Remote servers |
|---|---|---|---|
| Claude Code | `fastmcp install claude-code` | calls `claude mcp add` (finds `claude` on PATH or `~/.claude/local/claude`) | `claude mcp add` with an HTTP URL |
| Claude Desktop | `fastmcp install claude-desktop` | edits `claude_desktop_config.json`; restart the app fully | paid plans add URLs directly; otherwise a local stdio proxy |
| Cursor | `fastmcp install cursor [--workspace DIR]` | opens a Cursor deeplink (global), or writes `DIR/.cursor/mcp.json` | URL in Cursor settings |
| Gemini CLI | `fastmcp install gemini-cli` | calls `gemini mcp add` | `gemini mcp add` with a URL |
| Goose | `fastmcp install goose` | opens a `goose://` deeplink; runs via `uvx` | `goose configure` or `~/.config/goose/config.yaml` |
| anything else | `fastmcp install mcp-json [--copy]` | prints a `{name: {command, args, env}}` entry | write the entry by hand |
| ChatGPT | none | remote HTTP only, added in the UI | always remote |

Shared install flags: `--name`, `--with PKG` (repeatable), `--with-requirements FILE`,
`--with-editable DIR`, `--python 3.11`, `--project DIR` (selects the uv project; does not
change the working directory, so use absolute paths for files), `--env KEY=VAL`,
`--env-file .env`. A `fastmcp.json` can stand in for the server file
(`fastmcp install cursor fastmcp.json`); `install mcp-json` reads only its `source` and
`environment.dependencies`.

Host gotchas:

- **Claude Desktop and Cursor run servers in a clean environment**: nothing from your
  shell, so pass every variable with `--env`. Claude Desktop also needs `uv` on its PATH;
  on macOS the docs recommend `brew install uv`.
- In hand-written `uv run` args, order matters: `--python` / `--project` first, then
  `--with` packages, then `fastmcp run path`.
- **Goose** uses `uvx`, so `--project`, `--with-requirements` and `--with-editable` are not
  available, and its deeplink cannot carry env vars (add them with `goose configure`, or
  under `envs:` in the YAML).
- **VS Code** reads `.vscode/mcp.json` under a top-level `servers` key, not `mcpServers`.
- For a published package, write the entry yourself:
  `{"command": "uvx", "args": ["--from", "pkg", "cmd"]}`.

### The mcp.json shape

```json
{
  "mcpServers": {
    "local": {"command": "uv", "args": ["run", "--with", "fastmcp", "fastmcp", "run", "/abs/server.py"],
              "env": {"API_KEY": "..."}},
    "remote": {"url": "https://weather.example.com/mcp", "transport": "http",
               "headers": {"X-Api-Key": "..."}}
  }
}
```

- `command` is required for local entries; `env` values must be strings.
- Remote entries use `url`. FastMCP infers the transport: a URL ending in `/sse` is SSE,
  anything else streamable HTTP; it also reads a `type` field (Claude Code / VS Code style).
- FastMCP's own `Client` accepts this whole file (multi-server `MCPConfigTransport`); if any
  backend is legacy, the whole set negotiates the handshake era.

### Claude Desktop without remote support: a stdio proxy

```python
from fastmcp import Client
from fastmcp.client.auth import BearerAuth
from fastmcp.server import create_proxy

backend = Client("https://api.example.com/mcp", auth=BearerAuth(token="..."))
proxy = create_proxy(backend, name="Remote via stdio")

if __name__ == "__main__":
    proxy.run()          # stdio by default
```

### ChatGPT

- Server must be public over HTTP (`mcp.run(transport="http", port=8000)`; `ngrok http
  8000` while developing). Add it under Settings, Connectors, with the `/mcp` URL.
- **Chat mode** needs Developer Mode switched on, and the connector enabled per chat.
- **Deep Research** (and any connector added without Developer Mode) requires exactly two
  tools: `search(query) -> {"ids": [...]}` and `fetch(id) -> record`; it uses nothing else.
- Mark read-only tools so ChatGPT skips the confirmation prompt:
  `@mcp.tool(annotations=ToolAnnotations(read_only_hint=True))` with `ToolAnnotations` from
  `mcp.types` (the docs also show the camelCase alias `readOnlyHint`, which still works).
- Since 4.2.9, a server bound to `127.0.0.1`/`localhost` answers a foreign `Host`/`Origin`
  with **421**, which catches ngrok and reverse proxies: add the public hostname via
  `allowed_hosts` / `FASTMCP_HTTP_ALLOWED_HOSTS`, or set `host_origin_protection=False`.

## Calling a FastMCP server from AI SDKs

Hosted connectors (Anthropic, OpenAI) fetch your server **from the provider's cloud**, so
it must be reachable on a public URL; they read **tools only** (no resources or prompts).
Gemini and Pydantic AI run a FastMCP `Client` in your process, so stdio, in-memory and
private URLs all work.

| SDK | Where the server runs | How it is wired | Auth |
|---|---|---|---|
| Anthropic Messages API | public URL | `client.beta.messages.create(..., betas=["mcp-client-2025-11-20"], mcp_servers=[{"type": "url", "url": ".../mcp", "name": "dice"}], tools=[{"type": "mcp_toolset", "mcp_server_name": "dice"}])` | `"authorization_token": token` in the server entry |
| OpenAI Responses API | public URL | `tools=[{"type": "mcp", "server_label": "dice", "server_url": ".../mcp", "require_approval": "never"}]` | `"headers": {"Authorization": "Bearer ..."}` |
| Gemini (`google-genai`) | anywhere a FastMCP `Client` can reach | inside `async with mcp_client:` pass `tools=[mcp_client.session]` in `GenerateContentConfig` | whatever the `Client` uses (`auth=BearerAuth(...)`, OAuth) |
| Pydantic AI | anywhere | `MCPToolset(target)` in `Agent(..., toolsets=[...])` | `headers=`, `auth="oauth"`, or a prepared `Client` |

- Anthropic: every `mcp_servers` entry needs a matching `mcp_toolset` in `tools`, or the
  request is rejected. Chat Completions and the Assistants API at OpenAI do not take MCP
  servers; only the Responses API does.
- Gemini: `google-genai` up to 3.9.0 crashes converting FastMCP tools
  (`'bool' object has no attribute 'items'`) because FastMCP schemas carry
  `"additionalProperties": false`; use a newer release.
- Pydantic AI: install `pydantic-ai-slim[mcp]>=2.45` (2.32 through 2.44 import `httpx`
  without declaring it, and FastMCP 4 no longer installs it). `MCPToolset` accepts what
  `Client` accepts: a `FastMCP` object, a URL, a `Path` to a script, a transport.
  `load_mcp_toolsets("mcp_config.json")` returns one toolset per server, tool names
  prefixed with the server key. `elicitation_handler=` has the FastMCP client handler
  signature; on 2026-07-28 connections FastMCP still calls it for input-required results
  even if Pydantic AI warns that it won't.
- For a quick bearer-protected demo, the docs pair `JWTVerifier(public_key=...,
  audience=...)` with `RSAKeyPair.generate()` / `create_token(audience=...)` from
  `fastmcp.server.auth.providers.jwt`. `RSAKeyPair` is for tests only.

## Identity providers

Every provider is passed as `FastMCP(..., auth=provider)` and needs HTTP transport and a
`base_url` (the public URL clients reach; callbacks go to `base_url` + `redirect_path`,
default `/auth/callback`). In FastMCP 3+ **nothing is read from environment variables
automatically**: pass `client_id`, secrets and so on yourself (`os.environ[...]`).

Three shapes, chosen by what the identity service supports:

- **Remote OAuth** (`RemoteAuthProvider`): the IdP supports Dynamic Client Registration or
  CIMD, so clients register with it directly; FastMCP only verifies tokens and publishes
  protected-resource metadata. No client secret on the server.
- **OAuth proxy** (`OAuthProxy`) / **OIDC proxy** (`OIDCProxy`): the IdP has no DCR, so
  FastMCP fronts one pre-registered app, lets MCP clients register with *it*, and issues its
  own tokens. Needs the app's client id and secret; production wants `jwt_signing_key` and
  persistent `client_storage`.
- **Authorization middleware**: third-party policy engines that sit after authentication.

All provider classes live in `fastmcp.server.auth.providers.<module>`.

| Service | Class (module) | Shape | Main arguments |
|---|---|---|---|
| Auth0 (Auth for MCP) | `Auth0MCPProvider` (`auth0`) | remote, DCR/CIMD | `config_url`, `base_url` |
| Auth0 (fixed app) | `Auth0Provider` (`auth0`) | OIDC proxy | `config_url`, `client_id`, `client_secret`, `audience`, `base_url` |
| AuthKit (WorkOS) | `AuthKitProvider` (`workos`) | remote, DCR/CIMD | `authkit_domain`, `base_url` |
| WorkOS Connect | `WorkOSProvider` (`workos`) | OAuth proxy | `client_id`, `client_secret`, `authkit_domain`, `base_url` |
| Authplane (self-hosted) | `AuthplaneAuthProvider` (`authplane`) | remote, DCR/CIMD | `issuer`, `base_url`, `required_scopes` |
| AWS Cognito | `AWSCognitoProvider` (`aws`) | OIDC proxy | `user_pool_id`, `aws_region`, `client_id`, `client_secret`, `base_url` |
| Microsoft Entra ID | `AzureProvider` (`azure`) | OAuth proxy | `client_id`, `client_secret`, `tenant_id`, `base_url`, `required_scopes` (at least one) |
| Entra, validate only | `AzureJWTVerifier` (`azure`) inside `RemoteAuthProvider` | token check | for Managed Identity / Container Apps setups |
| Descope | `DescopeProvider` (`descope`) | remote, DCR | `config_url`, `base_url` |
| Discord | `DiscordProvider` (`discord`) | OAuth proxy | `client_id`, `client_secret`, `base_url` |
| GitHub | `GitHubProvider` (`github`) | OAuth proxy | `client_id`, `client_secret`, `base_url` |
| Google | `GoogleProvider` (`google`) | OAuth proxy | `client_id`, `client_secret`, `base_url`, `required_scopes` |
| Hugging Face | `HuggingFaceProvider` (`huggingface`) | OAuth proxy | `client_id`, `client_secret` (or public app + `jwt_signing_key`), `base_url` |
| Keycloak (26.6.0+) | `KeycloakAuthProvider` (`keycloak`) | remote, DCR | `realm_url`, `base_url`, `audience` recommended |
| OCI IAM | `OCIProvider` (`oci`) | OIDC proxy | `config_url`, `client_id`, `client_secret`, `base_url` |
| PropelAuth | `PropelAuthProvider` (`propelauth`) | remote, DCR | `auth_url`, `introspection_client_id`, `introspection_client_secret`, `base_url` |
| Scalekit | `ScalekitProvider` (`scalekit`) | remote, DCR | `environment_url`, `resource_id`, `base_url` |
| Supabase | `SupabaseProvider` (`supabase`) | remote, DCR | `project_url`, `base_url`, `algorithm` (match the project's signing key) |
| Eunomia | `create_eunomia_middleware(policy_file=...)` (package `eunomia-mcp`) | middleware | JSON policies; `eunomia-mcp init` / `validate` CLI |
| Permit.io | `PermitMcpMiddleware` (package `permit-fastmcp`) | middleware | `PERMIT_MCP_*` env vars, read at import time |

Provider notes:

- **Azure**: `identifier_uri` defaults to `api://{client_id}`; Graph scopes go in
  `additional_authorize_scopes` (requested at login, not checked on incoming tokens);
  US Government cloud via `base_authority="login.microsoftonline.us"`. For calling Graph as
  the user, the On-Behalf-Of flow needs `pip install 'fastmcp[azure]'`, delegated
  permissions with admin consent, and a tool parameter defaulting to
  `EntraOBOToken([...scopes])`, which arrives as a downstream access token.
- **AuthKit** defaults DCR clients to `client_secret_basic`, which some MCP clients
  mishandle; the page recommends registering them as public clients.
- **Keycloak** before 26.6.0 has a DCR bug that breaks MCP clients; the realm also needs a
  trusted-host policy allowing the server URL.
- Read the caller inside a tool with `get_access_token()` from
  `fastmcp.server.dependencies` (`token.claims[...]`). Role checks: `require_roles` from
  `fastmcp.server.auth`, which takes a mandatory `extract` function for the provider's
  claim shape (`cognito:groups`, `realm_access.roles`).
- Test any of them with `Client("http://localhost:8000/mcp", auth="oauth")`, which runs the
  browser flow.
- A server whose OAuth `issuer_url` differs from `base_url` forces every client to
  re-authorize once when moving to FastMCP 4 (see `upgrading.md`).

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
