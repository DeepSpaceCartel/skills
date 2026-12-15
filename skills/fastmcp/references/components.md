# Components: the server, tools, resources, prompts

How a FastMCP 4 server is built: the `FastMCP` object and its constructor options, then the
three component kinds (tools, resources and resource templates, prompts) and the features
that cut across them: argument completion, icons, list pagination, component versions,
enable/disable visibility and tool fingerprints. The request-time side (`Context`,
dependency injection, lifespan, logging, progress, elicitation, sampling) is in
`context.md`.

Sources: https://gofastmcp.com/servers/server, https://gofastmcp.com/servers/tools,
https://gofastmcp.com/servers/resources, https://gofastmcp.com/servers/prompts,
https://gofastmcp.com/servers/completions, https://gofastmcp.com/servers/icons,
https://gofastmcp.com/servers/pagination, https://gofastmcp.com/servers/versioning,
https://gofastmcp.com/servers/visibility, https://gofastmcp.com/servers/tool-fingerprinting

## Two facts about v4 that change everything below

- **Two protocol eras on one server.** FastMCP 4 runs on MCP Python SDK 2 and serves both
  the session-based "handshake" revisions (up to `2025-11-25`) and the stateless
  `2026-07-28` revision. `fastmcp.Client` negotiates the modern one by default. Anything
  that needs the server to push a request to the client mid-call (sampling, roots,
  `ctx.elicit()`) behaves differently per era; see `context.md`.
- **Protocol types live in `mcp_types`; `mcp.types` is an alias** of the same objects.
  Python attribute names are now snake_case (`input_schema`, `mime_type`, `is_error`,
  `read_only_hint`); the wire stays camelCase. Reading a camelCase attribute still works
  but emits `FastMCPDeprecationWarning` and is scheduled for removal.

## The server object

```python
from fastmcp import FastMCP

mcp = FastMCP("Orders", instructions="Look orders up with find_order first.")

if __name__ == "__main__":
    mcp.run()                                   # stdio (default)
    # mcp.run(transport="http", host="127.0.0.1", port=9000)
```

Keep the `__main__` guard (clients spawn the module as a subprocess). Transports: `stdio`
(default), `http` (Streamable HTTP), `sse` (deprecated).

**Gotcha (4.2.9):** `run()` bound to `127.0.0.1`/`localhost` now answers `421` to a request
whose `Host` or `Origin` names another host, so ngrok-style tunnels and proxies are refused
until you list the hostname in `FASTMCP_HTTP_ALLOWED_HOSTS` (or pass `allowed_hosts`), or
set `host_origin_protection=False`. Apps served via `http_app()` are not affected.

### Constructor options

| Group | Parameter | What it does |
|---|---|---|
| Identity | `name` | Display name; random if omitted |
| | `instructions` | Text clients hand the model about how to use the server |
| | `version` | Server version; defaults to the fastmcp version |
| | `website_url`, `icons` | Shown by clients (see Icons) |
| | `experimental_capabilities` | Free-form dict under `capabilities.experimental` |
| Composition | `tools` | Tools to register without decorators |
| | `auth` | `AuthProvider` for HTTP transports |
| | `middleware`, `providers`, `transforms` | Cross-cutting hooks; dynamic component sources; presentation rewrites |
| | `lifespan` | Startup/shutdown logic (`context.md`) |
| Behaviour | `on_duplicate` | `"warn"` (default, new replaces old), `"error"` (`ValueError`), `"replace"`, `"ignore"` |
| | `strict_input_validation` | `False` (default) coerces `"10"` to `10`; `True` rejects |
| | `mask_error_details` | Hide ordinary exception text from clients; env `FASTMCP_MASK_ERROR_DETAILS` |
| | `list_page_size` | Page size for every `*/list`; `None` returns everything |
| | `tasks` | Default for `@mcp.tool(task=...)`; needs `fastmcp-tasks` |
| | `client_log_level` | Floor for `ctx.log()` messages sent to clients |
| | `dereference_schemas` | Inline `$ref` in sent schemas (default `True`) |
| | `resource_security` | Path screening for templates (default on) |
| | `request_state_security` | Shared sealing keys for multi-round requests (`context.md`) |
| | `cache_ttl`, `cache_scope` | Freshness hints on list/read responses (4.0+) |
| Storage | `session_state_store` | `AsyncKeyValue` store for session state; in-memory by default |

- `dereference_schemas` works at serve time (stored schemas keep `$ref`); turn it off only
  when every client understands `$ref`.
- `cache_ttl` is in **seconds**; `cache_scope` without it raises. Never `"public"` for
  per-user data. Clients honour it only if they opt in on the modern protocol.
- Removed in v4: `FastMCP(sampling_handler=...)` and `sampling_handler_behavior=` raise
  `TypeError`; `as_proxy`, `import_server`, `mount(prefix=...)` and server `remove_tool()`
  are gone (use `mount(server, namespace=...)` and `mcp.local_provider.remove_tool(...)`).

Extra HTTP routes: `@mcp.custom_route("/health", methods=["GET"])` on a Starlette handler.

## Tools

```python
from typing import Annotated, Literal
from pydantic import Field
from fastmcp import FastMCP

mcp = FastMCP("Catalog")

@mcp.tool
def search_products(
    query: str,
    limit: Annotated[int, Field(ge=1, le=100)] = 10,
    sort: Literal["relevance", "price"] = "relevance",
    category: str | None = None,
) -> list[dict]:
    """Search the catalog.

    Args:
        query: Free-text search terms.
        category: Restrict to one category.
    """
    ...
```

- Name = function name, description = docstring above `Args`, schema = signature; no
  default means required. `*args`/`**kwargs` are **rejected** on tools and prompts.
- `@mcp.tool`, `@mcp.tool(...)`, `mcp.tool(fn)` and `mcp.add_tool(fn)` all register.

### Decorator arguments

| Argument | Use |
|---|---|
| `name`, `description` | Override function name / docstring (docstring `Args` still feed parameter descriptions) |
| `title` | Display title; falls back to `annotations.title`, then a title made from the name. Some clients drop untitled tools |
| `tags` | `set[str]` for visibility filtering |
| `annotations` | `ToolAnnotations` or dict of behaviour hints |
| `meta` | Static metadata on the listed tool |
| `output_schema` | Override the schema inferred from the return annotation |
| `timeout` | Seconds; foreground calls only |
| `version` | See Versioning |
| `icons` | See Icons |
| `run_in_thread` | Sync functions only; `False` runs on the event loop |
| `task` | Background execution; needs the tasks extension |
| `auth` | Per-tool authorization checks |
| `app` | Render the result as an MCP Apps UI (needs `fastmcp[apps]`; evolving) |

Removed in v4: `exclude_args=` (inject the value with `Depends()` instead) and
`serializer=` (return a `ToolResult`).

### Methods on classes

`@mcp.tool` on a method would expose `self`. Mark the method with the standalone
`@tool()` from `fastmcp.tools`, then `mcp.add_tool(instance.method)`; the schema then
omits `self`. Same pattern: `fastmcp.resources.resource`, `fastmcp.prompts.prompt`.

### Argument types and descriptions

- Any Pydantic-supported type works: scalars, `datetime`/`date`/`timedelta` (ISO strings),
  collections, `Optional`/unions, `Literal`, `Enum`, `Path`, `UUID`, dataclasses, models.
- `Enum`: clients send the **value** (`"red"`), the function gets the member.
- `bytes` arrives as the raw string, **not** base64-decoded. Take `str` and decode yourself.
- Model parameters must arrive as JSON objects; a JSON **string** of the object fails even
  in lenient mode.
- Descriptions, highest precedence first: `Field(description=...)` or
  `Annotated[x, "text"]` (single-string shorthand), then the docstring's `Args` entry
  (Google, NumPy or Sphinx style; 3.2.4+). `Field` also carries `ge/le/gt/lt`,
  `min_length/max_length`, `pattern`, `title`. Prefer `Annotated[..., Field(...)]` over
  `Field` as the default value.
- Hide a parameter from the model (user id, a DB handle) by giving it a dependency:
  `user_id: str = Depends(get_user_id)`. See `context.md`.

### Strict vs lenient validation

| Input | default (lenient) | `strict_input_validation=True` |
|---|---|---|
| `"10"` for `int`, `"true"` for `bool`, `["1"]` for `list[int]` | coerced | rejected |
| ISO date strings, enum values, UUID strings | accepted | accepted |
| `"abc"` for `int` | rejected | rejected |

### Sync vs async

`async def` runs on the event loop (prefer it for I/O); plain `def` runs in a worker thread.
`run_in_thread=False` keeps a sync tool on the loop thread for thread-bound libraries (COM,
tkinter, GPU drivers): it blocks every other request, and with `timeout` it is **rejected
at registration**.

### Return values

| Return | Sent as |
|---|---|
| `str` | text content |
| `bytes` | text (UTF-8 if decodable, else base64); use `File` for a typed blob |
| `fastmcp.utilities.types.Image` / `Audio` / `File` | image / audio content / embedded resource |
| MCP content blocks | as is |
| list of the above | one block each |
| `None` | empty result |
| `dict`, dataclass, Pydantic model | text (JSON) **and** `structuredContent` |
| `int`/`str`/`list[...]` with a return annotation | text and `structuredContent` `{"result": ...}` |
| `ToolResult` | exactly what you set |

Media helpers: `Image(path="chart.png")` or `Image(data=png_bytes, format="png")`; also
`name` (for `File`) and `annotations`. They convert only when returned directly or in a
list; inside a dict call `.to_image_content()` / `.to_audio_content()` /
`.to_resource_content()` yourself.

### Structured output and output schemas

- Object-like returns always produce `structuredContent`; scalars and lists only do when
  the return annotation yields an output schema.
- A primitive return annotation is wrapped as `{"result": value}` (structured output must be
  an object); the schema is marked `"x-fastmcp-wrap-result": true`.
- **Gotcha:** a bare `list`, `tuple`, `Sequence` or `list[Any]` describes nothing, so no
  output schema is inferred. Annotate the items (`list[dict]`, `list[int]`).
- A custom `output_schema` must be an object schema, and the tool must then return data
  matching it.

### ToolResult

`from fastmcp.tools import ToolResult`, then
`return ToolResult(content="42 matches", structured_content={"count": 42}, meta={...})`.

- `content` takes a string, content blocks or any JSON-able value; `structured_content` a
  dict. Give at least one; with only `structured_content`, its JSON becomes the text.
- With both, make the text carry the same facts: many clients pass only `content` to the
  model. Custom formats (YAML, Markdown tables) go into `content` this way.
- `is_error=True` reports a failed call without raising. `ToolResult.meta` is per call;
  `@mcp.tool(meta=...)` is static and appears in listings.

### Errors

| Raise | When |
|---|---|
| `fastmcp.exceptions.ToolError` | Expected failure the caller can act on (bad date range, unknown id) |
| `fastmcp.exceptions.ValidationError` | Argument or return validation (FastMCP raises it for you) |
| `fastmcp.exceptions.AuthorizationError` | An auth check or middleware denies access |
| `fastmcp.exceptions.NotFoundError` | Missing **component**, not a missing business entity |

- They come back as a tool result with `isError: true`, not a JSON-RPC error.
- `mask_error_details=True` hides other exceptions' text but still sends
  `ToolError`/`ValidationError` messages: keep them safe to show.
- `ToolError(msg, log_level=logging.WARNING)` lowers the server log level (default
  `ERROR`); it does not change the response or trace status.

### Timeouts

`@mcp.tool(timeout=30.0)` is opt-in per tool (no server default); expiry returns error
`-32000`. Async tools are cancelled at the next await; a sync thread cannot be stopped, so
the error waits for it and nothing is undone. Background (`task=True`) tools ignore it; use
Docket's `Timeout` dependency there.

### Annotations (behaviour hints)

```python
from mcp.types import ToolAnnotations

@mcp.tool(annotations=ToolAnnotations(read_only_hint=True, open_world_hint=False))
def get_user(user_id: str) -> dict: ...
```

| Hint | Spec default | Set it when |
|---|---|---|
| `read_only_hint` | false | The tool changes nothing (ChatGPT then skips the confirmation prompt) |
| `destructive_hint` | true | Leave true for irreversible writes; set false for safe writes |
| `idempotent_hint` | false | Repeating the same call has no further effect |
| `open_world_hint` | true | Set false when the tool only touches your own data |
| `title` | none | Display name |

Advisory only: they shape client UX, never security. A dict also works; the docs' own
examples pass camelCase names (`readOnlyHint=True`).

### Telling clients the tool list changed

Server-level adds, removals, enables and disables send nothing; clients notice on their
next list call.

- Modern clients: `await mcp.notify_tools_changed()` (and `notify_resources_changed()`,
  `notify_prompts_changed()`, `notify_resource_updated(uri)`). Needs no request in flight
  but reaches only listen streams open **in this process**, so each replica tells only its
  own listeners.
- Handshake-era clients: inside a request,
  `await ctx.send_notification(mcp_types.ToolListChangedNotification())` tells the caller.

## Resources and resource templates

```python
from fastmcp import FastMCP
mcp = FastMCP("Data")

@mcp.resource("data://config", mime_type="application/json")
def config() -> dict:
    return {"theme": "dark"}

@mcp.resource("weather://{city}/current")          # a template: placeholder = parameter
def weather(city: str) -> dict:
    return {"city": city, "temp": 22}
```

- The URI is required and is the identity; name and description come from the function.
  Also: `title`, `tags`, `icons`, `annotations`, `meta`, `version`, `auth`, and
  (templates, 4.0+) `security`. Sync/async and `Context` injection work as on tools.

### What a resource returns

| Return | Sent as |
|---|---|
| `str` | text, `text/plain` unless `mime_type` says otherwise |
| `bytes` | base64 blob; set `mime_type` |
| `dict`, `list`, numbers, `bool`, `None` | JSON text **with the declared MIME type** |
| `list[ResourceContent]` / `ResourceResult` | full control per item |

**Gotcha:** a dict is serialized as JSON but still labelled `text/plain` unless you pass
`mime_type="application/json"`. Set it whenever a client parses by content type.

`ResourceResult(contents, meta=, ttl_ms=, cache_scope=)` from `fastmcp.resources` takes a
str, bytes, or a list of `ResourceContent(content, mime_type=, meta=)`; non-string content
is JSON-encoded as `application/json`. `ttl_ms` is in **milliseconds** (server `cache_ttl`
is seconds); `ttl_ms=0` marks one read as stale at once.

`mcp.add_resource(...)` takes ready-made `TextResource`, `BinaryResource`, `FileResource`,
`DirectoryResource` or `HttpResource` (fetches `url` server-side; give it a custom-scheme
`uri` such as `docs://`, since an `https://` URI tells clients to fetch it themselves).

Annotations: `audience`, `priority` (0 to 1), `lastModified` (ISO 8601); others dropped.

### Template syntax (RFC 6570 subset)

| Form | Meaning |
|---|---|
| `{name}` | One path segment, required parameter |
| `{path*}` | Several segments including `/` |
| `{?a,b}` / `{&b}` | Optional query parameters; function params need defaults; values coerced to `int`/`float`/`bool` |
| `{?tags*}` | Repeatable query key into a `list` (required form for list-only types) |
| `items?q={q}` | Literal query text: a **required** query value, keys in template order, no extra keys |

Rules checked when the template is created: every required function parameter appears in
the path; every template variable is a function parameter; query variables have defaults.
`{+x}`, `{#x}`, `{.x}`, `{/x}`, `{;x}` and `{a,b}` raise. Templates may take `**kwargs`
(unlike tools and prompts). A function parameter left out of the template keeps its default
and is invisible to clients. Fragments (`#top`) are ignored for matching. One function can
back several templates: `mcp.resource("users://email/{email}")(lookup)`.

### Path security (4.0+, on by default)

Before a template handler runs, decoded parameter values are rejected if `..` climbs above
the value's start, if they look absolute, or if they hold a null byte. The client sees a
plain "not found". `foo/../bar`, `v1..v2`, `.env` pass.

- Exempt a parameter: `security=ResourceSecurity(exempt_params={"ref"})`.
- Disable per template with `security=None`, or server-wide with `resource_security=None`.
- **Screening is not containment.** When a value becomes a filesystem path, still resolve it
  and check `is_relative_to(root)`; raise `ResourceError` otherwise.

### Resource errors

`ResourceError` text always reaches the client; other exceptions are masked when
`mask_error_details=True`. In v4 a missing resource answers `-32602` (was `-32002`);
update clients that match on the number.

## Prompts

```python
from fastmcp.prompts import Message, PromptResult

@mcp.prompt
def review(code: str, focus: str = "bugs") -> list[Message]:
    """Ask for a code review."""
    return [Message(f"Review this for {focus}:\n{code}"),
            Message("Reading it now.", role="assistant")]
```

- Returns: `str` (one user message), `list[Message | str]`, or `PromptResult(messages,
  description=, meta=)`. `Message(content, role="user"|"assistant")` serializes dicts,
  lists and models to JSON text and passes MCP content blocks through.
- Decorator: `name`, `title`, `description`, `tags`, `icons`, `meta`, `version`, `auth`.
  Docstring `Args` feed argument descriptions; `Field(title=...)` adds titles (4.2.0+).
- **Arguments are strings on the wire.** Typed parameters (`list[int]`, `dict[str, str]`,
  `float`) are parsed from JSON strings, and FastMCP appends the expected JSON schema to each
  argument description. Keep the types simple; nested models parse unreliably.
- An explicit `PromptResult` does **not** inherit the prompt's description; plain returns do.

## Completions (4.0+)

One handler per server answers `completion/complete` for prompt arguments and template
parameters. Registering it is what advertises the capability.

```python
from mcp.types import PromptReference, ResourceTemplateReference

@mcp.completion
def complete(ref, argument, context):
    if isinstance(ref, ResourceTemplateReference) and argument.name == "repo":
        owner = context.arguments.get("owner") if context and context.arguments else None
        return [r for r in REPOS.get(owner or "", []) if r.startswith(argument.value)]
    return None                                       # "no suggestions"
```

- Return a list of strings, `None`, or `mcp.types.Completion(values, total, has_more)`.
  A bare string raises `TypeError`. Lists over 100 are truncated with `has_more=True`.
- Handlers may be async and can call `get_context()`.
- **Gotcha:** completion is not filtered by the referenced component's `auth=` or
  visibility. If the candidates themselves are sensitive, check the caller inside the
  handler and return `None`.

## Icons

`icons=[Icon(src=..., mime_type=..., sizes=["48x48"], theme="light"|"dark")]` from
`mcp.types`, on `FastMCP(...)` and on every component decorator. `theme` (4.0+) lets the
client pick a light or dark variant; omit it for an icon that reads on both. For embedded
icons use a data URI: `Icon(src=Image(path="logo.png").to_data_uri())`.

## Pagination

`FastMCP(..., list_page_size=50)` pages the four list calls with opaque cursors (off by
default; worth it past ~100 components). `Client.list_tools()` fetches all pages.

## Versioning

Register the same name twice with `@mcp.tool(version="1.0")` and `version="2.0"`.

- Clients list and call the **highest** version; `meta.fastmcp.versions` lists all
  visible ones. Pin from `Client.call_tool(..., version="1.0")` or via
  `_meta.fastmcp.version` in raw request params.
- **Either version every registration of a name or none**: mixing raises `ValueError`.
- PEP 440 strings compare numerically (`1.9 < 1.10`); others compare as strings; a leading
  `v` is ignored. Mixed schemes put every PEP 440 version below every other, so pick one.
- A pinned version that does not exist fails (`NotFoundError`; `ToolError` on the client).
  Unversioned components match any pin.
- Server side: `await mcp.get_tool("calculate", version=VersionSpec(eq="1.0"))` (from
  `fastmcp.utilities.versions`) returns `None` if absent.
  `mcp.local_provider.remove_tool(name, version=...)` drops one version, or all without it.
- Separate API surfaces: share a `LocalProvider` between servers and add
  `VersionFilter(version_lt="2.0")` / `VersionFilter(version_gte="2.0")` (from
  `fastmcp.server.transforms`). Unversioned components pass filters unless
  `include_unversioned=False`.

## Visibility

`mcp.disable(tags={"admin"})` blocklists; `mcp.enable(tags={"public"}, only=True)`
allowlists; `mcp.disable(keys={"tool:search@v1"})` hits one version of one tool.

- Filters: `names` (names, or URIs for resources), `keys`, `tags` (any one matches),
  `version` (`VersionSpec`), `components` (`{"tool","resource","template","prompt"}`).
- **Criteria in one call intersect.** `disable(names={"x"}, tags={"t"})` hides nothing if
  `x` lacks `t`, and fails silently. Use one call per criterion for a union.
- **Later calls win.** `enable(..., only=True)` first hides everything, including earlier
  allowlists. Provider-level rules run before server-level ones, so the server can override.
- Keys are `{type}:{identifier}@{version}` with the `@` always present (`tool:x@` when
  unversioned). A key without `@` matches nothing and warns. Read keys from
  `component.key`.
- Visibility is a default, not a guard: a later `enable()` or session rule can bring a
  component back. For things that must never be reachable, don't register them or use auth.
- Per-session rules: `ctx.enable_components()`, `ctx.disable_components()` (no `only`; use
  `match_all=True`), `ctx.reset_visibility()`. On `2026-07-28` connections they are scoped
  to the authenticated user; unauthenticated HTTP requests **raise**; stdio keeps one rule
  set per process.

## Tool fingerprinting

FastMCP gives you the parts, not a hash: `tool.key` (type, name, version) and
`tool.to_mcp_tool()` (the protocol object). Dump with
`model_dump(mode="json", by_alias=True, exclude_none=True)`, keep the fields that make up
your contract (always `inputSchema`; add `description`, `outputSchema`, `annotations`,
`_meta` as needed), serialize with `sort_keys=True, separators=(",", ":")`, and SHA-256 it.
Store a `{key: hash}` manifest per build and diff it in CI to catch schema drift.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
