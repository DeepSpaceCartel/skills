# Composition and transforms: providers, mounting, proxies, transforms

Where a FastMCP server's components come from and how they are reshaped on the way to the
client: the provider model (local, filesystem, mounted, proxied, custom), `mount()` and
namespacing, proxying remote or subprocess servers, and the transform chain (tool
transformation, tool search, CodeMode, prompts and resources exposed as tools). Middleware,
sessions, tasks and the other runtime concerns are in `middleware-and-operations.md`.

Sources: https://gofastmcp.com/servers/providers/overview,
https://gofastmcp.com/servers/providers/local,
https://gofastmcp.com/servers/providers/filesystem,
https://gofastmcp.com/servers/providers/proxy,
https://gofastmcp.com/servers/providers/custom,
https://gofastmcp.com/servers/composition,
https://gofastmcp.com/servers/transforms/transforms,
https://gofastmcp.com/servers/transforms/namespace,
https://gofastmcp.com/servers/transforms/tool-transformation,
https://gofastmcp.com/servers/transforms/tool-search,
https://gofastmcp.com/servers/transforms/code-mode,
https://gofastmcp.com/servers/transforms/prompts-as-tools,
https://gofastmcp.com/servers/transforms/resources-as-tools

## The model in one paragraph

A server answers `list_*` and `get_*` by asking each of its **providers**, then passes the
results through **transforms** (provider-level first, then server-level), then through
**middleware**. Providers decide *what exists*; transforms decide *how it is named and shaped*;
middleware decides *what this request may do*. Pick the layer by that rule: sourcing
belongs in a provider, renaming or hiding belongs in a transform, per-request policy belongs in
middleware. Providers and transforms arrived in 3.0; everything below holds for 4.x.

## Providers

| Provider | Holds | You get it from |
|---|---|---|
| `LocalProvider` | Components defined in code | `@mcp.tool` / `@mcp.resource` / `@mcp.prompt`, `mcp.add_tool()` |
| `FileSystemProvider` | Decorated functions found in `.py` files under a root | `FileSystemProvider(root, reload=False)` |
| `FastMCPProvider` | Another in-process `FastMCP` server | `mcp.mount(server)` or `FastMCPProvider(server)` |
| `ProxyProvider` | A remote or subprocess MCP server, through a client | `create_proxy(target)` / `ProxyProvider(client_factory)` |
| `SessionProvider` | `create_session` / `end_session` tools | `mcp.add_provider(SessionProvider())` (see the operations file) |
| Skill providers | `skill://` resources plus Skills discovery | `fastmcp.skills.provider` (see the operations file) |
| Your subclass of `Provider` | Anything: a database, an API, config | `FastMCP(providers=[...])` or `mcp.add_provider()` |

Register with `FastMCP("name", providers=[...])` or `mcp.add_provider(p, namespace="")`.

**Resolution order.** A lookup by name or URI asks every provider and returns the **highest
version** among matches; for equal or absent versions, the provider registered first wins.
`LocalProvider` is always first, so a decorator-defined tool beats an equal-version mounted
one, but a higher version elsewhere still wins.

### LocalProvider

- Duplicates follow `on_duplicate`: `"warn"` (log and replace; default on `FastMCP`),
  `"error"` (raise `ValueError`; default on a standalone `LocalProvider`), `"replace"`,
  `"ignore"`.
- Remove with `mcp.local_provider.remove_tool(name)` / `remove_resource(uri)` /
  `remove_prompt(name)`. Each removes all versions unless `version=` is passed, and raises
  `KeyError` when nothing matches.
- A standalone `LocalProvider()` has the same decorators and can be attached to several servers
  (`FastMCP("a", providers=[shared])`): a reusable component library or a test fixture.
- Build components without a server with `Tool.from_function(fn, name=...)`,
  `Resource.from_function(fn, uri=...)`, `Prompt.from_function(fn)`.

### FileSystemProvider

Directory-as-registry: each file imports nothing from the server and marks functions with the
standalone decorators `@tool` (`fastmcp.tools`), `@resource(uri)` (`fastmcp.resources`) and
`@prompt` (`fastmcp.prompts`), which take the same options as the server-bound ones.

```python
from pathlib import Path
from fastmcp import FastMCP
from fastmcp.server.providers import FileSystemProvider

mcp = FastMCP("app", providers=[FileSystemProvider(Path(__file__).parent / "components")])
```

- Scans every `.py` recursively; skips `__init__.py`, `__pycache__` and module attributes that
  start with `_`. Folder layout is cosmetic.
- With an `__init__.py` at the root, files import as package members, so relative imports work;
  without one they load by file location.
- A file that fails to import is **logged and skipped**; the rest still load. Inspect
  `provider.failed_files` (path to error) if startup should fail instead.
- `reload=True` re-scans on every request. Development only. Modules the host already
  imported stay cached, so keep shared helpers outside the scanned folder.
- It is a `LocalProvider` built with `on_duplicate="replace"`.

### Custom providers

Subclass `Provider` and override the async `_list_tools`, `_list_resources`,
`_list_resource_templates`, `_list_prompts` you need (the rest return empty). The public
`list_*` methods wrap yours and apply transforms, so do not override those.

- `_get_*` default to scanning the list for the highest version; override only when a single
  fetch is cheaper.
- Return working objects (`Tool.from_function(...)`): the provider is not involved when the
  tool runs.
- Override `lifespan()` (an `@asynccontextmanager`) to open and close connections; FastMCP
  enters it with the server.
- **4.1+:** `required_extensions()` bundles the MCP extensions your components need; they
  follow the provider through mounts and aggregates if the extension sets `auto_register`.
- Provider vs middleware: let the provider source *every* possible component and filter per
  request with middleware or visibility, rather than having middleware conjure components.

## Mounting and composing servers

```python
main = FastMCP("Main")
main.mount(weather, namespace="weather")    # weather's get_data -> weather_get_data
main.mount(calendar, namespace="calendar")
```

- The link is **live**: tools added to the child after mounting show up through the parent.
- `mount(server, namespace=None, tool_names=None)`. `tool_names` maps original tool names to
  custom ones, overriding the namespaced name. A cycle raises `ValueError`.
- **`mount()` returns `None`.** To give a mounted server its own transforms, build
  `FastMCPProvider(child)`, call `provider.add_transform(...)`, then
  `main.add_provider(provider, namespace="api")`.
- The child's lifespan runs when the parent starts; its middleware runs only for its own
  components, after the parent's middleware.
- **State does not cross the mount.** `ctx.set_state()` in parent middleware is invisible to a
  child tool unless both servers share one `session_state_store` (or the value is set with
  `serializable=False` for request scope).
- Tag filters on the parent (`main.enable(tags={...}, only=True)`) apply to mounted
  components too.
- `@child.custom_route(...)` HTTP routes are forwarded to the parent **without** the namespace
  prefix.
- **4.1+:** auto-registering extensions bundled with the child's providers move up to the
  parent. Finish composing before the server starts; a provider that brings a *new*
  extension after extension lifespans have begun raises `RuntimeError`.

**Gotcha, mixed versions without a namespace.** One server refuses a versioned and an
unversioned component under the same name, but two unnamespaced mounts can produce that mix.
Listings then show only the versioned one, while a request for a version it lacks runs the
unversioned one. Namespace the mount or version both.

**Cost.** Every parent `list_tools()` fans out to every mounted server; an HTTP proxy adds
roughly 300-400 ms per listing against 1-2 ms locally. Keep mount trees shallow.

## Namespacing

`mount(..., namespace="api")`, `add_provider(..., namespace="api")` and an explicit
`Namespace("api")` transform all do the same thing:

| Component | Original | With `Namespace("api")` |
|---|---|---|
| Tool / prompt | `my_tool` | `api_my_tool` |
| Resource | `data://info` | `data://api/info` |
| Template | `data://{id}` | `data://api/{id}` |
| URI without `://` | `urn:example:config` | unchanged (can collide) |

**Gotcha, links get rewritten.** A `ResourceLink` returned by a namespaced tool or prompt is
re-prefixed so the client can read it back through the parent. This hits *every* `scheme://`
link, so `https://example.com/x` becomes `https://api/example.com/x`. Return external URLs as
plain text.

## Proxying remote or subprocess servers

`create_proxy(target, *, mode=None, **settings)` (from `fastmcp.server`) returns a
`FastMCPProxy`, which is a `FastMCP` server. `target` may be a URL, a `Path` to a script, a
transport (`NpxStdioTransport`, `UvxStdioTransport`, `StreamableHttpTransport`), an
`mcpServers` config dict, a `FastMCP` instance or a `Client`.

```python
from fastmcp.server import create_proxy

bridge = create_proxy("https://api.example.com/mcp", name="bridge")
if __name__ == "__main__":
    bridge.run()                      # remote HTTP served locally over stdio

main.mount(create_proxy({"mcpServers": {"default": {"command": "npx",
           "args": ["-y", "@modelcontextprotocol/server-github"]}}}), namespace="github")
```

| Use it to | Note |
|---|---|
| Bridge transports | HTTP to stdio or stdio to HTTP (`proxy.run(transport="http", port=...)`) |
| Aggregate backends | A multi-entry `mcpServers` config prefixes each with its key |
| Gate a backend | Add `auth`, middleware, visibility or transforms on the proxy |
| Hide or rename backend tools | `proxy.disable(names={...})` or a `ToolTransform`; the components are mirrors |

Rules:

- **Lazy.** Neither building the proxy nor starting it contacts the backend. Each request
  connects on demand. With the default `provider_error_strategy="warn"` a failing backend is
  logged and skipped; `"raise"` surfaces the error.
- **Session isolation by default.** Each request gets a fresh backend session. Passing an
  *already-connected* `Client` shares one session across all callers: risk of context mixing.
  A connected `ProxyClient` is the exception (it is re-spawned per request).
- **Reuse for stateless backends only.** `FastMCPProxy(client_factory=lambda: shared)` with one
  `ProxyClient(...).new()` skips the handshake per call. Set `forward_incoming_headers=False`
  on it, or the first caller's headers leak to everyone.
- **Header forwarding.** Incoming headers (including `Authorization`) go to HTTP/SSE backends
  unless the proxy has its own `auth`, in which case the client's token is *not* forwarded.
  Use `ProxyClient(transport, forward_incoming_headers=False)` when the backend has its own
  credentials.
- **Forwarded features.** Roots, sampling, elicitation, logging and progress pass through, and
  roots/sampling/elicitation are declared upstream only if your client declared them. Turn one
  off with `ProxyClient(..., sampling_handler=None)` etc. Protocol extensions are *not*
  forwarded, except Skills with `create_proxy(..., skills=True)`.
- **4.0: results are relayed, not validated** against the backend's output schema; the end
  client validates. Non-object structured output is wrapped under `result` for pre-2026-07-28
  clients.
- **4.0: protocol-era mirroring.** With no `mode`, the backend session uses the same era the
  front client negotiated (handshake era up to 2025-11-25, or the stateless 2026-07-28 era), per
  request. `mode="auto"` pins every backend to the modern era; do this only for a backend that
  speaks one era. A passed-in `Client` keeps its own mode.
- **List cache (3.2+).** `ProxyProvider(factory, cache_ttl=300)` caches backend listings across
  sessions; `cache_ttl=0` for backends whose catalog changes.
- Gateways that should also show backend `instructions` and `_meta` add
  `ProxyMetadataMiddleware(provider)` (`identity="upstream"` to adopt the backend's
  `serverInfo`).

## Transforms

A transform sits between providers and the client. List methods are pure functions over
sequences; get methods are middleware-style with `call_next`, mapping the requested name back
to the original. Add one with `FastMCP(transforms=[...])`, `mcp.add_transform(t)` or
`provider.add_transform(t)`.

- **Order:** the first transform added is innermost (nearest the provider). A
  `ToolTransform` added after `Namespace("api")` must key on `api_<name>`.
- **Provider vs server level:** provider transforms run first and affect one source; server
  transforms see the already-transformed names of every source.

| Need | Transform | Import |
|---|---|---|
| Prefix names to avoid clashes | `Namespace` | `fastmcp.server.transforms` |
| Rename or reshape tools you do not own | `ToolTransform` | `fastmcp.server.transforms` |
| Hide or show by name, tag or key | `Visibility` | `fastmcp.server.transforms` |
| Serve only some versions | `VersionFilter` | `fastmcp.server.transforms` |
| Hundreds of tools, tight context | `RegexSearchTransform` / `BM25SearchTransform` | `fastmcp.server.transforms.search` |
| Many tools *and* multi-step chains | `CodeMode` (experimental) | `fastmcp.experimental.transforms.code_mode` |
| Client lacks prompt support | `PromptsAsTools(mcp)` | `fastmcp.server.transforms` |
| Client lacks resource support | `ResourcesAsTools(mcp)` | `fastmcp.server.transforms` |

### Custom transforms

Subclass `Transform`; override `list_tools(tools)` and
`get_tool(name, call_next, *, version=None)` (and the resource, template and prompt pairs).
**Gotcha:** get methods must accept the keyword-only `version` and pass it on as
`call_next(name, version=version)`, or lookups through the transform raise `TypeError`.

## Tool transformation

Two mechanisms:

| | `ToolTransform({...})` | `Tool.from_tool(tool, ...)` |
|---|---|---|
| When applied | Lazily, as tools flow through the chain | Immediately, producing a new `Tool` |
| Use for | Mounted, proxied or third-party tools | Tools you hold before registering |
| Keys | Original name mapped to `ToolTransformConfig` | Keyword arguments |
| Argument changes | `arguments={...: ArgTransformConfig}` | `transform_args={...: ArgTransform}` |
| Only here | `version`, `enabled` | `annotations`, `output_schema`, `transform_fn` |
| Argument extras only here | (defaults limited to JSON scalars) | `default_factory`, `type` |

```python
from fastmcp.server.transforms import ToolTransform
from fastmcp.tools.tool_transform import ToolTransformConfig

mcp.add_transform(ToolTransform({
    "verbose_internal_data_fetcher": ToolTransformConfig(name="search",
                                                         description="Search the database."),
}))
```

- Argument options: `name`, `description`, `default`, `hide`, `required` (only `True`),
  `examples`.
- `hide=True` with `default=` or `default_factory=` injects a value the client never sees
  (API keys, request ids, the current user's id in a per-user tool factory).
- `default_factory` needs `hide=True`; a hidden argument cannot be `required`; `required=True`
  cannot have a default.
- `transform_fn` wraps execution. Inside it, `await forward(**new_names)` calls the original
  with arguments mapped back; `forward_raw(**original_names)` skips the mapping.
- The standalone `@tool` decorator (`fastmcp.tools`) makes a tool without registering it, which
  is the natural input to `Tool.from_tool()`.
- **Gotcha:** a `ToolTransformConfig` that cannot apply (hides a required argument with no
  default, names an unknown argument) is checked when the tool arrives. FastMCP logs an error
  and **drops that one tool**; clients then get an unknown-tool error for it.

## Tool search (3.1+)

`list_tools` returns only `search_tools` and `call_tool`; every real tool stays callable.
Search controls discovery, not access.

| Transform | Query argument | Best when |
|---|---|---|
| `RegexSearchTransform()` | `pattern` (Rust regex syntax, case-insensitive) | The model writes precise patterns; deterministic results |
| `BM25SearchTransform()` | `query` (natural language) | Free-text needs, nuanced descriptions |
| `JevSearchTransform()` (experimental, `fastmcp[jev]`, `TYPESAFE_API_KEY`) | `query` | Little shared vocabulary; "nothing fits" must return empty |

- Shared options: `max_results=5`, `always_visible=[...]` (pinned in the listing and left out
  of results), `search_tool_name`, `call_tool_name`, `search_result_serializer`
  (`serialize_tools_for_output_markdown` uses about a third of the tokens of the JSON default).
- Regex: no lookaround or backreferences; an invalid pattern or one over 1,000 characters
  returns an empty list; a search stops after about a second. Python-only syntax such as
  `(?=...)`, `\Z` and `(?a)` must be rewritten.
- BM25 indexes lazily and rebuilds when the hash of searchable text changes.
- The `call_tool` proxy goes through the normal pipeline (transforms, middleware, auth),
  refuses to call the synthetic tools, and refuses tools the caller cannot see. Results
  honour visibility, auth and app-only filtering; session visibility changes show up at once.
- Inner calls through `call_tool` run in the foreground: a task `"required"` tool fails there.

## CodeMode (experimental, 3.1+)

`pip install "fastmcp[code-mode]"`. Replaces the catalog with discovery meta-tools plus
`execute`, which runs model-written Python in a sandbox. There `await call_tool(name, params)`
is the only function, and the block's `return` value is all the model sees.

```python
from fastmcp.experimental.transforms.code_mode import CodeMode, GetSchemas, Search

mcp = FastMCP("srv", transforms=[CodeMode(
    discovery_tools=[Search(default_detail="detailed"), GetSchemas()],  # two-stage
    max_tool_calls=50, wall_clock_timeout_secs=60)])
```

| Pattern | `discovery_tools` | Fits |
|---|---|---|
| Three-stage (default) | `[Search(), GetSchemas()]` | Large or complex catalogs |
| With categories | `[GetTags(), Search(), GetSchemas()]` | Tagged catalogs |
| Two-stage | `[Search(default_detail="detailed"), GetSchemas()]` | Smaller catalogs |
| See everything | `[ListTools(), GetSchemas()]` | Under about 20 tools |
| Single-stage | `[]` plus `execute_description=` listing the tools | A few well-known tools |

- Detail levels: `"brief"` (names and one line), `"detailed"` (compact Markdown of parameters),
  `"full"` (JSON schema). `Search` defaults to brief, `GetSchemas` to detailed. `GetTags`
  supports brief and full only. `Search(default_limit=None, search_fn=...)` swaps the ranking.
- A tool with no output schema returns text; a bare value comes back as `{"result": ...}`.
- Limits: `MontySandboxProvider()` defaults to 30 s (`max_feed_duration_secs`) and 100 MB
  (`max_memory`); `limits=None` removes them. Sandbox durations **exclude** time waiting on
  tools, so set `wall_clock_timeout_secs` to bound a hung backend. `max_tool_calls` defaults to
  50. Unknown limit keys raise; `max_duration_secs` and `max_allocations` are gone.
- **Gotcha:** a real tool named `search`, `get_schema` or `execute` is shadowed inside
  `execute`. Rename one (`Search(name="find_tools")`, `execute_tool_name="run_workflow"`).
- Tool calls from the sandbox run with the caller's auth, but the tools themselves keep full
  server access. A custom `SandboxProvider` must isolate untrusted code; never use `exec()`.
- **Client side:** `CodeModeClient(Client(url))` from `fastmcp.experimental.client.code_mode`
  gives any server the same tools, with the sandbox in your process; wrap a `ClientGroup` to
  chain tools across servers.

## Prompts and resources as tools

For hosts that only speak tools. Both take the **server**, not a provider, because the
generated tools call back through the server's middleware chain (auth, visibility, rate limits
apply). To expose a subset, put it on a dedicated server and mount that.

| Transform | Adds | Notes |
|---|---|---|
| `PromptsAsTools(mcp)` | `list_prompts`, `get_prompt(name, arguments)` | Highest version only; output is JSON with `messages` |
| `ResourcesAsTools(mcp)` | `list_resources`, `read_resource(uri)` | Both `readOnlyHint=True`; templates listed with `uri_template`; binary returned base64 |

`ResourcesAsTools` is also how a tool-only host reaches `skill://` files.

## Choosing quickly

- Splitting one codebase into modules: `mount()` with namespaces, or `FileSystemProvider`.
- Someone else's MCP server: `create_proxy()` and mount; reshape with `ToolTransform`.
- Components from data: a custom `Provider` with a `lifespan`.
- Catalog too large for context: tool search first; CodeMode when tasks chain several calls.
- Old client: `PromptsAsTools` / `ResourcesAsTools`.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
