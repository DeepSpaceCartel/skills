# Apps: interactive UIs returned from tools

How FastMCP builds MCP Apps: tools whose result the host renders as a live UI (table,
chart, form, dashboard) inside the conversation instead of text. Covers the four ways to
build one (Prefab components on `app=True`, `FastMCPApp` with backend tools, generative UI,
hand-written HTML), the ready-made providers (`Approval`, `Choice`, `FileUpload`,
`FormInput`), how the pieces fit together on the wire, local preview with `fastmcp dev
apps`, host support and the traps. Server basics (tools, resources, providers, mounting)
are assumed.

Sources: https://gofastmcp.com/apps/overview, https://gofastmcp.com/apps/quickstart,
https://gofastmcp.com/apps/prefab, https://gofastmcp.com/apps/fastmcp-app,
https://gofastmcp.com/apps/generative, https://gofastmcp.com/apps/low-level,
https://gofastmcp.com/apps/development, https://gofastmcp.com/apps/examples,
https://gofastmcp.com/apps/architecture, https://gofastmcp.com/apps/providers/approval,
https://gofastmcp.com/apps/providers/choice, https://gofastmcp.com/apps/providers/file-upload,
https://gofastmcp.com/apps/providers/form; the protocol is the MCP Apps extension,
https://modelcontextprotocol.io/docs/extensions/apps

## What an MCP App is

- Two halves: a **tool** and a **`ui://` resource** holding HTML. Tool metadata
  (`_meta.ui.resourceUri`) links them. The host reads the resource, renders it in a
  **sandboxed iframe**, and pushes the tool result in over `postMessage`.
- The UI can call server tools back through the host (`tools/call` relayed over
  `postMessage`), so buttons and forms can do server work.
- FastMCP's default UI layer is **Prefab** (`prefab_ui`), a Python component library. You
  return components; FastMCP serves a shared JS renderer that paints them.
- The extension id is `io.modelcontextprotocol/ui` (`fastmcp.apps.UI_EXTENSION_ID`).
  FastMCP advertises it only when the server actually serves an app.

Install: `pip install "fastmcp[apps]"` (pulls in `prefab-ui`).

**Pin `prefab-ui` yourself.** It changes often and breaks; FastMCP sets only a minimum
version.

## Which pattern

| Need | Use | Model sees |
|---|---|---|
| Show data: table, chart, dashboard, client-side filters/toggles | `@mcp.tool(app=True)` returning Prefab | the tool |
| UI that reads/writes server data (forms, search, CRUD) | `FastMCPApp` with `@app.ui()` + `@app.tool()` | entry points only |
| Let the model write the UI for the data at hand | `mcp.add_provider(GenerativeUI())` | `generate_prefab_ui`, `search_prefab_components` |
| Your own HTML/JS, a map, a 3D viewer, a framework | `AppConfig(resource_uri=...)` + `ui://` resource | the tool |
| Confirm, pick, upload, fill a form | a built-in provider | one entry tool each |

Start with the first row; move down only when it stops being enough.

## Host support

- The docs publish **no host compatibility list**. They say only that not every host
  supports the extension. Screenshots are from Goose, and the examples page names Goose and
  Claude Desktop as hosts to try.
- Check per request and degrade to text when the client lacks it:

```python
from fastmcp import Context
from fastmcp.apps import AppConfig, UI_EXTENSION_ID

@mcp.tool(app=AppConfig(resource_uri="ui://my-app/view.html"))
async def report(ctx: Context) -> str:
    if ctx.client_supports_extension(UI_EXTENSION_ID):
        return rich_payload()
    return plain_text_summary()
```

- `fastmcp dev apps` (below) is the host to test with when no real one is at hand.

## Interactive tools (`app=True`)

```python
from prefab_ui.app import PrefabApp
from prefab_ui.components import Column, DataTable, DataTableColumn
from prefab_ui.components.charts import PieChart

@mcp.tool(app=True)
def team_directory() -> PrefabApp:
    with PrefabApp() as app:                    # root; everything inside is the view
        with Column(gap=4, css_class="p-6"):
            PieChart(data=counts, data_key="count", name_key="office", show_legend=True)
            DataTable(columns=[DataTableColumn(key="name", header="Name", sortable=True)],
                      rows=members, search=True)
    return app
```

- `app=` accepts `True`, an `AppConfig`/`PrefabAppConfig`, or a dict. If you omit it,
  FastMCP still treats the tool as a Prefab UI when the return annotation is a Prefab type
  (`PrefabApp`, a `Component`, or a union with one).
- A single component (`DataTable`, `BarChart`) can be returned directly; wrap in
  `PrefabApp` when you need layout, initial state or theme.
- `with` blocks nest components; the indentation is the layout (`Column`, `Row`, `Grid`).
  Any component works as a table cell value (e.g. a `Badge`).
- Charts: `BarChart`, `LineChart`, `AreaChart`, `PieChart`, `RadarChart`, `RadialChart`,
  all fed a list of dicts plus keys (`ChartSeries(data_key=...)`, `x_axis=`).

**Client-side reactivity, no server round trip:**

- `PrefabApp(state={...})` declares initial state. Named inputs (`Select(name="region")`,
  `Switch(name=...)`) write their key.
- `Rx("key.path")` (or `STATE.key`, from `prefab_ui.rx`) is a live browser-side expression,
  not a Python value; it supports arithmetic, comparisons, `.then()` ternaries and pipes like
  `.currency()`. `$event` is the event payload (e.g. the clicked row).
- Actions such as `SetState("selected", Rx("$event"))` attach to `on_click`,
  `on_row_click`, `on_change`, `on_submit`. `If(...)` (from
  `prefab_ui.components.control_flow`) renders conditionally; `let=` binds derived values.

**What the model sees:** by default only the text `"[Rendered Prefab UI]"`. If the model
must reason about the data, return `ToolResult(content="<summary>",
structured_content=view)` (from `fastmcp.tools`): the user gets the UI, the model the
summary.

**External content:** the iframe CSP is deny-by-default. Declare extra domains:
`@mcp.tool(app=PrefabAppConfig(csp=ResourceCSP(frame_domains=[...])))`.
`PrefabAppConfig()` with no arguments equals `app=True`.

## FastMCPApp: UI plus backend tools

```python
from prefab_ui.actions import SetState, ShowToast
from prefab_ui.actions.mcp import CallTool
from prefab_ui.rx import RESULT
from fastmcp import FastMCP, FastMCPApp

app = FastMCPApp("notes-acme")

@app.tool()                                  # backend: visibility ["app"]
def add_note(title: str, body: str) -> list[dict]:
    notes.append({"title": title, "body": body}); return list(notes)

@app.ui()                                    # entry point: visibility ["model"]
def notes_app() -> PrefabApp:
    with Column(gap=4) as view:
        with ForEach("notes") as note:
            Text(note.title)
        with Form(on_submit=CallTool("add_note",
                  on_success=[SetState("notes", RESULT), ShowToast("Saved", variant="success")],
                  on_error=ShowToast("Failed", variant="error"))):
            Input(name="title", required=True); Input(name="body", required=True)
            Button("Add")
    return PrefabApp(view=view, state={"notes": list(notes)})

mcp = FastMCP("Notes", providers=[app])      # or mcp.add_provider(app)
```

| Decorator | Default visibility | Options |
|---|---|---|
| `@app.ui()` | `["model"]` | `name`, `description`, `title`, `tags`, `icons`, `annotations`, `auth`, `timeout` |
| `@app.tool()` | `["app"]` | `name`, `description`, `model`, `auth`, `timeout` |
| `@app.tool(model=True)` | model and app | same |

- **Why not `CallTool` inside a plain `app=True` tool?** It works until the server is
  mounted under a namespace: `save_contact` becomes `contacts_save_contact` and the button
  points at nothing. Inside a `FastMCPApp`, every `CallTool` (by name string or by passing
  the function) is resolved at serialization to whatever the outermost server lists, through
  mounts, namespaces and gateways.
- `CallTool(name_or_fn, arguments={...}, on_success=, on_error=, result_key=)`. Arguments
  may be `Rx`/`STATE` references. `RESULT` is the return value inside `on_success`, `ERROR`
  the error inside `on_error`. `result_key="contacts"` is shorthand for
  `on_success=SetState("contacts", RESULT)`. Action lists run in order and stop at the first
  error.
- Inside a `Form`, named inputs become the tool's arguments. `Form.from_model(Model,
  on_submit=CallTool(...))` builds the inputs from a Pydantic model (`str`→text, `Literal`→
  select, `bool`→checkbox; titles and defaults respected); the backend tool can take the
  model as its parameter.
- Client-side actions: `SetState`, `ToggleState`, `AppendState`, `PopState`, `ShowToast`.
  Loading pattern: `SetState("saving", True)` before the call, reset it in both callbacks,
  `disabled=Rx("saving")`.
- `app.run()` wraps the app in a throwaway `FastMCP` server for development.

**Rules:**

- **App names must be unique within a server.** A backend tool's identity is a hash of the
  app name and the tool's registered name, nothing else, so two copies of
  `FastMCPApp("contacts")` collide under any namespaces and FastMCP refuses to route
  (`Ambiguous app tool ...`). Name per tenant: `"contacts-acme"`, `"contacts-globex"`.
- Names shaped `__<12 lowercase hex>_<name>` are reserved for generated addresses and
  rejected with `ValueError` at registration. `__save` is fine.

## Visibility is not security

- `visibility=["app"]` asks the **host** to leave a tool out of the model's list. The server
  cannot tell a model call from a UI call on the same connection, and any client that knows
  the name (or the hashed address) can call it.
- FastMCP's own model-facing surfaces (tool search, code mode) also drop app-only tools, but
  direct `tools/call` still works.
- Protect sensitive backend tools with `auth=` checks, server authorization and input
  validation, exactly as for any tool.
- On `AppConfig`, omitting `visibility` means both audiences.

## Custom HTML (low level)

```python
from fastmcp.apps import AppConfig, ResourceCSP

@mcp.tool(app=AppConfig(resource_uri="ui://qr/view.html"))
def generate_qr(text: str) -> ToolResult: ...

@mcp.resource("ui://qr/view.html",
              app=AppConfig(csp=ResourceCSP(resource_domains=["https://unpkg.com"])))
def view() -> str:
    return HTML    # loads @modelcontextprotocol/ext-apps, new App(...), app.connect()
```

- `ui://` resources are served as `text/html;profile=mcp-app` automatically.
- In the page, the `@modelcontextprotocol/ext-apps` JS SDK's `App` gives `ontoolresult`,
  `callServerTool({name, arguments})`, `onhostcontextchanged`, `getHostContext()`. The host
  side of the handshake is `AppBridge`.
- `app=` also takes a camelCase dict (`{"resourceUri": "ui://..."}`), the wire form.

`AppConfig` fields:

| Field | Where | Purpose |
|---|---|---|
| `resource_uri` | tools only | the linked `ui://` resource |
| `visibility` | tools only | `["model"]`, `["app"]` or both |
| `csp` | both | `ResourceCSP` |
| `permissions` | both | `ResourcePermissions(camera=, microphone=, geolocation=, clipboard_write=)`, each `{}` to request |
| `domain` | both | stable sandbox origin |
| `prefers_border` | both | border hint |

Setting `resource_uri` or `visibility` on a resource is an error: the resource is the UI.

| `ResourceCSP` field | Opens |
|---|---|
| `connect_domains` | fetch, XHR, WebSocket |
| `resource_domains` | scripts, styles, images, fonts |
| `frame_domains` | nested iframes |
| `base_uri_domains` | `base-uri` |

Default CSP allows inline script and style only, no network. Hosts may refuse permissions;
feature-detect in JS.

## Generative UI

```python
from fastmcp.apps.generative import GenerativeUI
mcp.add_provider(GenerativeUI())   # tool_name=, components_tool_name=, include_components_tool=
```

- Registers `generate_prefab_ui` (takes Prefab Python in `code`, plus `data` whose keys
  become globals), `search_prefab_components` (introspects the installed Prefab; space-
  separated terms match separately; `detail=` forces full or short output), and a streaming
  renderer resource.
- While the model is still writing, the host streams partial arguments
  (`ontoolinputpartial`) and browser-side Pyodide renders whatever already compiles. At the
  end the server re-runs the full code in its own Pyodide sandbox and the validated result
  replaces the preview.
- **Requirements:** Deno on `PATH` for the server sandbox (not installed for you; calls fail
  without it). Pyodide downloads on first use. CSP for the browser side is set up by the
  provider.
- **Limits:** standard library and Prefab only. NumPy, pandas, requests and the like raise
  `ImportError`.

## Built-in providers

Each is a `FastMCPApp` you add with `mcp.add_provider(...)` (or `providers=[...]`).

| Provider (import from `fastmcp.apps.*`) | Tools registered | Result reaches the model via |
|---|---|---|
| `approval.Approval()` | `request_approval` (model) | `SendMessage`: `"<summary>" — I selected: Approve` |
| `choice.Choice()` | `choose` (model) | `SendMessage`: `"<prompt>" — I selected: <option>` |
| `file_upload.FileUpload()` | `file_manager`, `list_files`, `read_file` (model); `store_files` (app) | the model calls `list_files`/`read_file` |
| `form.FormInput(model=M)` | `collect_<modelname>` (model); `submit_form` (app) | only if `send_message=True` |

**Approval and Choice are advisory.** The chat is not blocked while the card is open; the
tool description tells the model to wait for the "I selected:" message, but nothing forces
it. Enforce real gates server-side. After a click, the buttons are replaced with
"Response sent."

- `Approval(name="Approval", title=, approve_text=, reject_text=, approve_variant=,
  reject_variant=)`. The model may override all but `name` per call (`summary`, `details`,
  `title`, button texts and variants).
- `Choice(name="Choice", title=, variant=)`. The model passes `prompt`, `options`, and may
  override `title`.

**FormInput:**

- `FormInput(model=, name=, title=, submit_text="Submit", tool_name=, on_submit=,
  send_message=False)`. Tool name defaults to `collect_` + lowercased class name
  (`ShippingAddress` → `collect_shippingaddress`).
- Submissions are validated against the model. `on_submit(instance) -> str` processes them;
  without it the validated JSON is returned.
- **Default `send_message=False`: the model never sees the submission**, only the form shows
  "Submitted.". Set `True` to post it into the chat and trigger the next turn.
- The model may pass `title`, `submit_text` and `default` (partial pre-fill; needs
  `prefab-ui>=0.19.1`).
- Field mapping: `str` text, `int`/`float` number, `bool` checkbox, `datetime.date` date
  picker, `Literal` select, `SecretStr` password; `json_schema_extra={"ui": {"type":
  "textarea"}}` for multiline. One provider per model; several can coexist.

**FileUpload:**

- `FileUpload(name="Files", max_file_size=10 MiB, max_total_size=None,
  file_ttl_seconds=None, title=, description=, drop_label=)`. `max_file_size` is checked in
  the drop zone and again on the server. `max_total_size` caps decoded bytes across all
  scopes (a batch is all-or-nothing); TTL expiry runs lazily on store/list/read, no timer.
- Files bypass the model's context: the UI calls `store_files` directly.
- Default store is in memory, per scope:

| Connection | Scope key |
|---|---|
| legacy, stateful (stdio, SSE, stateful HTTP) | MCP session id |
| legacy, **stateless HTTP** | new session every request: uploads vanish; **must** override `_get_scope_key` |
| modern, authenticated | the token's subject (no subject: that access token only) |
| modern, unauthenticated stdio | one store for the process |
| modern, **unauthenticated HTTP** | rejected with an error; add auth or override `_get_scope_key` |

- Override `_get_scope_key(self, ctx)` with a stable id from `get_access_token()`
  (`fastmcp.server.dependencies`) and **raise** when the token or its `subject` is missing;
  a fallback value would pool every anonymous caller together. Return a constant only if you
  truly want shared storage.
- Persistent storage: override `on_store(files, ctx)` (each file has `name`, `size`, `type`,
  base64 `data`), `on_list(ctx)` (summaries with `name`, `type`, `size`, `size_display`,
  `uploaded_at`) and `on_read(name, ctx)` (metadata plus `content` or `content_base64`).
  Retention options then are yours to implement.

## Under the hood

Pipeline: Python components → JSON tree (`PrefabApp.to_json()`, with `$prefab` version,
`view`, optional `state`) → `structuredContent` on the tool result → renderer iframe →
host.

- `app=True` stamps a placeholder `ui://prefab/renderer.html`; on listing FastMCP rewrites
  it to a shared `ui://prefab/renderer/<hash>/renderer.html`. Tools with identical renderer
  settings share one resource; different CSP, permissions, domain or border settings get
  separate ones.
- The renderer page is built when read: by default a small page that loads version-pinned
  assets from a CDN (domains come from `get_renderer_csp()`); `PREFAB_BUNDLED_RENDERER=1`
  serves a self-contained page instead (useful where the CDN is blocked).
- `FastMCPApp` tags tools with `meta["fastmcp"]["app"]` and `meta["ui"]["visibility"]`.
  `CallTool` references become `__<12-hex>_<name>` identity addresses, listed in
  `_meta.fastmcp.toolNames`; each server layer rewrites them to its listed name on the way
  out. Unrewritten addresses (behind tool search or code mode) still resolve through
  `get_tool_by_hash`, only for tools whose visibility includes `"app"`, with transforms,
  enablement and auth applied as usual. Hashed names are routing ids, not secrets.
- If an app backend and a gateway are deployed separately, upgrade both: gateways cannot
  rewrite the older `<hash>_<name>` form.

## Local preview: `fastmcp dev apps`

```bash
fastmcp dev apps server.py            # or server.py:mcp
fastmcp dev apps server.py:mcp --mcp-port 9000 --dev-port 9090 --no-reload
```

| Flag | Default |
|---|---|
| `--mcp-port` | 8000 (your server, Streamable HTTP) |
| `--dev-port` | 8080 (picker UI) |
| `--reload` / `--no-reload` | on |
| `--host` | `127.0.0.1` |
| `--log-panel` / `--no-log-panel` | on |

- The picker lists tools that carry UI metadata, builds an argument form from each input
  schema, and opens the result in a new tab through a real `AppBridge`. A same-origin proxy
  at `/mcp` forwards to your server. An inspector panel shows JSON-RPC and `postMessage`
  traffic.
- Open the startup URL the terminal prints (it changes every run). Reload restarts the
  server only; relaunch the tool to see changes.
- The iframe sandbox blocks `localStorage`, popups, `alert` and `confirm`; real hosts are
  similar, so don't rely on them.
- First run downloads `@modelcontextprotocol/ext-apps` from npm; behind a mirror set
  `npm_config_registry`. Modules also load from `esm.sh`, which cannot be changed.
- Runnable examples live in `examples/apps/` (sales dashboard, system monitor with
  `SetInterval` polling, quiz, media picker, Leaflet map via Prefab's `Embed`, contacts).

## Gotchas

- Pin `prefab-ui`.
- Visibility and approval cards are UX, not access control.
- One copy of each app name per server; namespaces don't separate copies.
- A plain `app=True` tool calling other tools by name breaks once mounted; use
  `FastMCPApp`.
- The model sees `"[Rendered Prefab UI]"` unless you return a `ToolResult` with a summary.
- `FormInput` hides submissions from the model unless `send_message=True`.
- `FileUpload` on stateless HTTP or unauthenticated modern HTTP needs a custom
  `_get_scope_key`.
- Generative UI needs Deno and has no third-party packages.
- Any external script, API or frame needs a CSP entry; the default allows no network.
- No host list is published; branch on `client_supports_extension(UI_EXTENSION_ID)`.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
