# Auth: verifying tokens, OAuth providers, authorization checks, client credentials

How a FastMCP server proves who is calling (an `AuthProvider` passed as `auth=`), how it
decides what each caller may see and run (auth checks and `AuthMiddleware`), and how a
`fastmcp.Client` presents credentials (bearer token, interactive OAuth, client credentials,
CIMD). Ends with the security mistakes that recur. Transports, mounting and the CLI are in
deployment-and-cli.md.

Sources: https://gofastmcp.com/servers/auth/authentication,
https://gofastmcp.com/servers/auth/token-verification,
https://gofastmcp.com/servers/auth/remote-oauth,
https://gofastmcp.com/servers/auth/oauth-proxy,
https://gofastmcp.com/servers/auth/oidc-proxy,
https://gofastmcp.com/servers/auth/full-oauth-server,
https://gofastmcp.com/servers/auth/multi-auth,
https://gofastmcp.com/servers/authorization,
https://gofastmcp.com/clients/auth/bearer,
https://gofastmcp.com/clients/auth/oauth,
https://gofastmcp.com/clients/auth/client-credentials,
https://gofastmcp.com/clients/auth/cimd,
https://gofastmcp.com/cli/auth

## Ground rules

- **Auth exists only on HTTP transports** (`http`/`streamable-http` and legacy `sse`).
  Over stdio there is no token: `get_access_token()` returns `None` and every auth check
  is skipped. The local process boundary is the only protection there.
- **The default is `auth=None`: an open endpoint.** Anyone who can reach the URL can call
  every component that has no auth check of its own. If a gateway in front enforces auth
  instead, FastMCP does not check that it does; you must also block direct access.
- **Authentication happens at the transport, before any authorization check.** With a
  provider set, a request without a valid token is refused outright (401). Auth checks
  only choose between callers who already hold valid tokens.
- **Keep secrets in the environment**, not in code: `GitHubProvider(client_id=os.environ[...],
  ...)`. There are no reserved env var names for provider settings; pick your own.
- **Pass the server's public URL as `base_url`**, including any mount prefix, but not the
  MCP path: a server at `https://api.example.com/mcp` takes
  `base_url="https://api.example.com"`.

## Choosing a server-side option

| Situation | Use | Class |
|---|---|---|
| Tokens already come from your own issuer (JWT or opaque); clients know how to get them | token verification | `JWTVerifier`, `IntrospectionTokenVerifier`, a `TokenVerifier` subclass |
| IdP lets clients register themselves (DCR) or accepts CIMD: Descope, WorkOS AuthKit, Keycloak | remote OAuth | `RemoteAuthProvider` (or a ready-made subclass) |
| IdP needs a manually registered app with fixed credentials: GitHub, Google, Azure, AWS, Discord | OAuth proxy | `OAuthProxy` (or a ready-made subclass) |
| Same as above, and the IdP publishes `/.well-known/openid-configuration` | OIDC proxy | `OIDCProxy` |
| Air-gapped or compliance case no external IdP can meet | your own authorization server | subclass `OAuthProvider` |
| Several token sources at once (interactive users plus service tokens, or two issuers) | composition | `MultiAuth` |
| Local development and tests | throwaway verifiers | `StaticTokenVerifier`, `DebugTokenVerifier`, `RSAKeyPair` |

Pure token verification serves no OAuth discovery metadata, so MCP clients cannot find
out on their own where to get a token. Use it for internal and machine callers; anything
that should "just work" in Claude, Cursor or another interactive client needs remote
OAuth or a proxy.

Ready-made subclasses (class names in `fastmcp.server.auth.providers.*`; check each
integration page for its parameters):

| Built on | Providers |
|---|---|
| `RemoteAuthProvider` | `AuthKitProvider`, `DescopeProvider`, `KeycloakAuthProvider`, `SupabaseProvider`, `ScalekitProvider`, `PropelAuthProvider`, `AuthplaneAuthProvider`, `Auth0MCPProvider` |
| `OAuthProxy` | `GitHubProvider`, `GoogleProvider`, `AzureProvider`, `DiscordProvider`, `WorkOSProvider`, `ClerkProvider`, `HuggingFaceProvider` |
| `OIDCProxy` | `Auth0Provider`, `AWSCognitoProvider`, `OCIProvider` |

## Token verification

`TokenVerifier` is the base: subclass it and implement `verify_token(token)`, returning an
`AccessToken` when the token is good and `None` otherwise. All verifiers look the same to
the rest of the server, so authorization code does not care about the token format.

**JWT with a JWKS endpoint** (the normal production case; keys rotate without redeploys):

```python
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import JWTVerifier

verifier = JWTVerifier(
    jwks_uri="https://auth.example.com/.well-known/jwks.json",
    issuer="https://auth.example.com",
    audience="mcp-production-api",
    required_scopes=["mcp:access"],   # optional: every token must carry these
)
mcp = FastMCP("Protected API", auth=verifier)
```

- Keys are cached for an hour. A token signed with an unknown key id triggers a refetch,
  but at most once per `jwks_refresh_interval` (default 30 s, failures included);
  `jwks_refresh_interval=0` refetches on every miss.
- Default algorithm is `RS256`. Set `algorithm=` for others: `RS*`, `PS*`, `ES*`,
  `Ed25519`, `Ed448` (legacy `EdDSA` also accepted).
- **Shared secret (HMAC):** pass the secret as `public_key=` (the name is historical) with
  `algorithm="HS256"`/`HS384`/`HS512`. Use a long random secret, internal services only.
- **Fixed key:** pass a PEM string as `public_key=` and no `jwks_uri`; no rotation.
- `ssrf_safe=True` hardens the JWKS fetch and cannot be combined with `http_client=`
  (raises `ValueError`).

**Opaque tokens via RFC 7662 introspection:**

```python
from fastmcp.server.auth.providers.introspection import IntrospectionTokenVerifier

verifier = IntrospectionTokenVerifier(
    introspection_url="https://auth.example.com/oauth/introspect",
    client_id="mcp-resource-server",
    client_secret=os.environ["INTROSPECTION_SECRET"],
    audience="mcp-production-api",
    required_scopes=["api:read"],
)
```

- Every request calls the introspection endpoint; nothing is cached unless you set
  `cache_ttl_seconds` (cache bounded by `max_cache_size`, default 10,000). Caching delays
  revocation by up to that TTL.
- `client_id`/`client_secret` authenticate the server **to the introspection endpoint**;
  they do not set the expected audience. Set `audience=` (a string or list) for that; with
  it set, a missing or malformed `aud` in the response is rejected.
- `client_auth_method`: `"client_secret_basic"` (default) or `"client_secret_post"`.

**Development only:**

- `StaticTokenVerifier(tokens={"dev-token": {"client_id": "alice", "scopes": [...]}})`:
  fixed tokens in plain text. Never in production.
- `DebugTokenVerifier()` accepts any non-empty token; `validate=` takes a sync or async
  callable for custom rules, with `client_id=` and `scopes=` to stamp on the result.
- `RSAKeyPair.generate()` plus `key_pair.create_token(subject=..., issuer=..., audience=...,
  scopes=[...])` mints real signed JWTs to test a `JWTVerifier(public_key=key_pair.public_key, ...)`.

**Shared HTTP client:** verifiers that make calls (and the convenience providers) take
`http_client=` (an `httpx2.AsyncClient`) for pooling, TLS or proxy settings. You own its
lifecycle: close it in the server `lifespan`.

**Session binding:** on Streamable HTTP each session belongs to the credential that opened
it (client id, issuer, subject). A different credential presenting the same
`Mcp-Session-Id` gets a 404, so a leaked session id alone is useless.

## Remote OAuth (IdP handles registration)

`RemoteAuthProvider` wraps any `TokenVerifier` and adds the protected-resource metadata
(`/.well-known/oauth-protected-resource`) that points clients at your IdP. Clients then
register and log in with the IdP directly and come back with a token your verifier checks.

```python
from pydantic import AnyHttpUrl
from fastmcp.server.auth import RemoteAuthProvider
from fastmcp.server.auth.providers.jwt import JWTVerifier

auth = RemoteAuthProvider(
    token_verifier=JWTVerifier(
        jwks_uri="https://auth.example.com/.well-known/jwks.json",
        issuer="https://auth.example.com",
        audience="mcp-production-api",
    ),
    authorization_servers=[AnyHttpUrl("https://auth.example.com")],
    base_url="https://api.example.com",
)
```

- Works only if the IdP supports DCR or CIMD; the registration methods clients get are
  whatever the IdP offers. Redirect URIs are validated by the IdP, not by FastMCP.
- `scopes_supported=` advertises a different spelling than the one validated (Azure-style
  `api://app/read` advertised, `read` checked). Defaults to the verifier's
  `required_scopes`. `challenge_scopes=` does the same for the `WWW-Authenticate` header.
- Subclass and extend `get_routes(mcp_path)` (call `super()` first) to add routes such as
  a forwarded `/.well-known/oauth-authorization-server`.

## OAuth proxy (IdP without DCR)

`OAuthProxy` pretends to be a DCR-capable authorization server towards MCP clients and uses
your one registered app towards the upstream provider. Clients register locally with the
proxy as public clients; your upstream secret never leaves the server.

```python
from fastmcp.server.auth import OAuthProxy

auth = OAuthProxy(
    upstream_authorization_endpoint="https://provider.com/oauth/authorize",
    upstream_token_endpoint="https://provider.com/oauth/token",
    upstream_client_id=os.environ["UPSTREAM_CLIENT_ID"],
    upstream_client_secret=os.environ["UPSTREAM_CLIENT_SECRET"],
    token_verifier=token_verifier,           # validates the provider's tokens
    base_url="https://your-server.com",
    jwt_signing_key=os.environ["JWT_SIGNING_KEY"],
    client_storage=encrypted_store,          # see "Production" below
)
```

**Upstream setup:** register `base_url` + `redirect_path` (default `/auth/callback`) as the
app's redirect URI, exactly. Change one, change the other.

**How it works:** the client's own (often random-port loopback) callback is stored; the
provider only ever sees the proxy's fixed callback; after the code exchange the proxy
redirects back to the client with a fresh code. PKCE runs on both legs. The client then
receives **FastMCP-issued JWTs** (HS256), never the upstream token; the upstream token is
kept encrypted in `client_storage` and looked up through the JWT's `jti` on every request.

Parameters that matter most:

| Parameter | Default | Notes |
|---|---|---|
| `require_authorization_consent` | `True` | consent page on every flow; `"remember"` silently re-approves same client/redirect/scopes (weaker, relies on `Sec-Fetch-Site`); `False` and `"external"` skip consent and the browser-binding cookie (`"external"` only silences the warning) |
| `allowed_client_redirect_uris` | `None` | `None`: registered URIs, loopback port may vary; `[]`: none allowed; list: wildcard patterns such as `"http://localhost:*"` |
| `valid_scopes` | verifier's `required_scopes` | full catalogue clients may request; enforced at registration |
| `forward_pkce` | `True` | turn off only for an upstream that rejects PKCE |
| `forward_resource` | `True` | forwards RFC 8707 `resource`; turn off if upstream rejects unknown params |
| `extra_authorize_params`, `extra_token_params` | `None` | e.g. Auth0's `{"audience": ...}` |
| `token_endpoint_auth_method` | basic with a secret, else `"none"` | or `"client_secret_post"` |
| `issuer_url` | `base_url` | OAuth identity (`iss`, metadata `issuer`); endpoints stay at `base_url` |
| `resource_base_url` | `None` | advertise the protected resource under another public URL |
| `fastmcp_access_token_expiry_seconds` | upstream lifetime | longer client-facing tokens; only honoured when upstream issues refresh tokens |
| `client_registration_ttl_seconds` | `None` | expire idle registrations; set it with Redis or any shared store, since registration is unauthenticated |
| `enable_cimd` | `True` | accept HTTPS-URL client ids |
| `consent_csp_policy` | built-in | `""` removes the consent page CSP |
| `identity_assertion` | `None` | `IdentityAssertion(trusted_issuers=[...])` enables the beta SEP-990 ID-JAG grant |

**Which verifier for the upstream:** JWT providers (Google, Azure) take `JWTVerifier`;
introspection-capable ones take `IntrospectionTokenVerifier`; GitHub and Discord have their
own (`GitHubTokenVerifier`, `DiscordTokenVerifier`).

**Scopes:** `required_scopes` on the verifier is what every token must carry and what the
`WWW-Authenticate` challenge asks for. `valid_scopes` is only the menu. Clients that follow
the challenge never ask for menu-only scopes, so either add them to `required_scopes` or
override `get_challenge_scopes(self, required_scopes=None)` to request more than you
validate.

**`application_type`** (from DCR, default `"native"`): native clients may use `https`,
private-use schemes (`vscode://...`), and plain `http` only to loopback; `"web"` clients
must use non-loopback `https`. Violations fail registration with `invalid_redirect_uri`.
`javascript:`, `data:`, `file:` and `vbscript:` are always refused.

**Production:** the defaults (signing key derived from the upstream secret, encrypted disk
store under the platform data directory) suit one dev machine only. For production set
both, together:

```python
from cryptography.fernet import Fernet
from key_value.aio.stores.redis import RedisStore
from key_value.aio.wrappers.encryption import FernetEncryptionWrapper

auth = GitHubProvider(
    client_id=os.environ["GITHUB_CLIENT_ID"],
    client_secret=os.environ["GITHUB_CLIENT_SECRET"],
    base_url="https://your-server.com",
    jwt_signing_key=os.environ["JWT_SIGNING_KEY"],
    client_storage=FernetEncryptionWrapper(
        key_value=RedisStore(host="redis.example.com", port=6379),
        fernet=Fernet(os.environ["STORAGE_ENCRYPTION_KEY"]),
    ),
)
```

Without an explicit key, rotating the upstream secret invalidates every token; without a
shared store, replicas don't recognise each other's tokens; without the Fernet wrapper,
upstream tokens sit in the store in plain text. A string key is stretched with PBKDF2;
`bytes` are used raw and need 32+ high-entropy bytes.

**Calling other APIs as the user:** don't forward the upstream token (that reintroduces
token passthrough). Exchange it (RFC 8693 or the IdP's on-behalf-of flow) using the token
from `get_access_token()` or the `CurrentAccessToken` dependency.

**ID-JAG caveat:** replay tracking of assertion `jti`s and revocation of the short-lived
tokens it mints are per process; behind several replicas use sticky routing or a shared
store at the token endpoint.

## OIDC proxy

`OIDCProxy` (from `fastmcp.server.auth.oidc_proxy`) is an `OAuthProxy` that reads the
endpoints from the provider's discovery document:

```python
from fastmcp.server.auth.oidc_proxy import OIDCProxy

auth = OIDCProxy(
    config_url="https://provider.com/.well-known/openid-configuration",
    client_id=os.environ["OIDC_CLIENT_ID"],
    client_secret=os.environ["OIDC_CLIENT_SECRET"],
    base_url="https://your-server.com",
)
```

- Builds a `JWTVerifier` itself unless you pass `token_verifier=`; `algorithm=` and
  `required_scopes=` apply only to that built-in verifier (passing them with your own
  verifier is an error).
- `audience=` is sent on both authorize and token requests (Auth0 needs it).
- `verify_id_token=True` checks the ID token instead of an opaque access token; the
  audience checked is `client_id`, and since ID tokens carry no scopes, `required_scopes`
  moves to the tokens FastMCP itself issues.
- `strict=` requires every mandatory OIDC field in the discovery document;
  `timeout_seconds` (default 10) bounds its fetch.
- Everything else (consent, redirect patterns, storage, signing key, CIMD) is as on
  `OAuthProxy`.

## Full OAuth server

Subclass `OAuthProvider` (`from fastmcp.server.auth import OAuthProvider`) only when no
external IdP will do. The base class serves the endpoints and protocol mechanics; you
implement storage and user login: `get_client`, `register_client`, `authorize`,
`load_authorization_code`, `exchange_authorization_code`, `load_refresh_token`,
`exchange_refresh_token`, `load_access_token`, `revoke_token` (`verify_token` already
calls `load_access_token`). Constructor: `base_url` plus optional `resource_base_url`,
`issuer_url`, `service_documentation_url`, `client_registration_options`,
`revocation_options`, `required_scopes`. You own PKCE, state, redirect validation, replay
protection and secure storage, and their bugs.

## MultiAuth

```python
from fastmcp.server.auth import MultiAuth

auth = MultiAuth(
    server=oauth_proxy,                         # optional; owns all OAuth routes/metadata
    verifiers={"internal": internal_jwt_verifier},  # tried after the server, in order
)
```

- Order: the server's `verify_token`, then each verifier; first `AccessToken` wins; all
  `None` means 401. Without a server no OAuth metadata is served (internal callers only).
- Name verifiers with a mapping, and the server with `server_source_id`. MultiAuth
  rewrites `get_access_token().client_id` to include the source; the verifier's own value
  is in `original_client_id`. Compare against that in checks. Duplicate derived identities
  (two static or two same-type custom verifiers) need explicit names.
- Challenge scopes: unset `required_scopes` delegates to the server (or the single
  verifier); with several verifiers and no server, no scopes are advertised unless you set
  `required_scopes`.

## Authorization

An auth check is any sync or async callable taking an `AuthContext` (`.token`,
`.component`) and returning `bool`. Several checks in a list must all pass.

| Check | Meaning |
|---|---|
| `require_scopes("read", "write")` | token holds every listed scope |
| `require_roles("admin", extract=lambda c: c["realm_access"]["roles"])` | every role present in the claim path you extract; a missing path denies |
| `restrict_tag("admin", scopes=["admin"])` | components tagged `admin` need the scope; others unaffected (use with `AuthMiddleware`) |
| your own function | anything in `ctx.token.claims`, `ctx.component.tags`, or an async lookup |

```python
from fastmcp import FastMCP
from fastmcp.server.auth import require_scopes, restrict_tag
from fastmcp.server.middleware import AuthMiddleware

mcp = FastMCP("Layered", middleware=[AuthMiddleware(auth=restrict_tag("admin", scopes=["admin"]))])

@mcp.tool(auth=require_scopes("write"), tags={"admin"})   # needs write AND admin
def purge() -> str: ...
```

- **Component `auth=`** (on `@mcp.tool`, `@mcp.resource`, `@mcp.prompt`): failing callers
  don't see the component in lists, and a direct call answers as if it did not exist.
- **`AuthMiddleware(auth=...)`**: applies to every component, filters lists and returns an
  explicit `AuthorizationError` on calls. Both layers are checked when both are present.
- Raise `AuthorizationError("reason")` to deny with a message; any other exception in a
  check is logged and treated as a silent denial.
- On a pure scope shortfall the middleware raises `InsufficientScopeError` whose
  `required_scopes` lists only the missing scopes (across stacked middlewares), so a client
  can step up in one round. A failing role or custom check yields a plain
  `AuthorizationError` with no scopes named, to avoid leaking requirements.
- In tools: `from fastmcp.server.dependencies import get_access_token`; the token has
  `token`, `client_id`, `scopes`, `expires_at`, `claims` (and `subject`).
- Role claims differ per IdP (Keycloak `realm_access.roles`, Entra `roles`, Cognito
  `cognito:groups`, Auth0 `permissions`); confirm against your own tenant.

## Client side

All options go in `auth=` on `Client(...)` or on a transport such as
`StreamableHttpTransport`. They apply to HTTP transports only. With `Client(auth=...)`
you never pass `mcp_url`; the transport supplies it.

| Caller | Use | Notes |
|---|---|---|
| Service with a static key or a token minted elsewhere | `auth="<token>"` or `BearerAuth(token=...)` | no `Bearer ` prefix in the string; for non-bearer schemes set `headers={"X-API-Key": ...}` on the transport |
| Person at a browser | `auth="oauth"` or `OAuth(...)` | authorization code + PKCE, discovery, DCR/CIMD, refresh |
| Unattended job with an id and secret | `ClientCredentialsOAuthProvider(...)` | client credentials grant; tokens in memory, re-fetched on expiry |
| Unattended job with a signed assertion | `PrivateKeyJWTOAuthProvider(...)` | RFC 7523; `SignedJWTParameters(...).create_assertion_provider()` or `static_assertion_provider` |
| App with a stable public identity | `OAuth(client_metadata_url="https://.../client.json")` | CIMD; falls back to DCR if the server does not advertise it |

```python
from fastmcp import Client
from fastmcp.client.auth import OAuth, ClientCredentialsOAuthProvider

async with Client("https://mcp.example.com/mcp", auth=OAuth(scopes=["read"])) as client:
    ...

m2m = ClientCredentialsOAuthProvider(
    client_id="svc", client_secret=os.environ["SVC_SECRET"],
    scopes=["read"], issuer="https://auth.example.com",
)
```

`OAuth` parameters worth knowing: `scopes`, `client_name`, `client_id` + `client_secret`
(+ `issuer`) for pre-registered clients (DCR is then skipped, and failures are not retried
with DCR), `client_metadata_url`, `token_storage`, `callback_port`, `callback_host`
(default `localhost`), `callback_timeout` (default 300 s). The flow: cached token → read
protected-resource and authorization-server metadata → pre-registered id, else CIMD, else
DCR → local callback server → browser → code exchange → cache → refresh when expired.

**Token storage:** `OAuth` keeps tokens in memory by default (and warns); a restart means
another browser login. For persistence pass an `AsyncKeyValue` store wrapped in
`FernetEncryptionWrapper` (e.g. a `FileTreeStore` with a key from the environment). A
client's token store holds credentials for every server it has visited; encrypt it.

**CIMD documents:** create with `fastmcp auth cimd create --name ... --redirect-uri
"http://localhost:*/callback" --client-id https://.../client.json`, host at a public HTTPS
URL with a non-root path whose address equals the `client_id` field, then check with
`fastmcp auth cimd validate <url>`.

## Security gotchas

- **Audience.** Always set `audience` on `JWTVerifier` and (if the AS returns `aud`) on
  `IntrospectionTokenVerifier`; otherwise tokens minted for other services pass. Provider
  verifiers such as `GitHubTokenVerifier` and `GoogleTokenVerifier` prove only that the
  token is valid at that provider: a GitHub personal access token verifies too. That is
  fine inside the proxy, which only verifies tokens it fetched itself; standalone it means
  "any account at that provider" unless constrained (`GoogleTokenVerifier` takes
  `audience=`).
- **Pin the issuer on the client.** Whenever the client holds a secret or signing key,
  set `issuer=` on `OAuth` or the client-credentials providers. Without it a malicious MCP
  server can point the client at an authorization server it controls and collect the
  credentials; with it a
  mismatch fails (`OAuthFlowError`) before anything is sent. Omitting it on the
  client-credentials providers is deprecated; rotate secrets that may have leaked.
- **Redirect URIs.** The upstream app's redirect URI must equal `base_url` +
  `redirect_path`. Restrict client callbacks with `allowed_client_redirect_uris`; redirect
  URIs with a fragment are always refused, and exact patterns match the query byte for byte.
- **Keep consent on.** `require_authorization_consent=True` is the only mode that fully
  blocks the confused-deputy attack, and its AS-in-the-middle variant, when either is run
  through the shared upstream app. Upstream consent screens do not substitute for it.
- **Store tokens encrypted**, server side (`client_storage`) and client side
  (`token_storage`). Set an explicit `jwt_signing_key` in production.
- **Custom routes are unauthenticated.** `@mcp.custom_route` endpoints never pass through
  the auth middleware; protect them yourself (e.g. mount in FastAPI and use its
  dependencies).
- **Mount prefixes.** When an OAuth-protected app is mounted under a prefix, the
  `.well-known` routes must be mounted at the root (deployment-and-cli.md).
- **Outbound SSRF guard.** Auth metadata and JWKS fetches refuse private and loopback
  addresses. Behind a mandatory egress proxy set `FASTMCP_SSRF_TRUST_PROXY=true`, which
  moves that guard to the proxy and ignores `NO_PROXY`.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
