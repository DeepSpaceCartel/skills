---
name: fastmcp
description: Building MCP servers, clients and apps in Python with FastMCP 4 (PrefectHQ, package `fastmcp`, docs at https://gofastmcp.com) - project-agnostic. Covers tools, resources, prompts and completions, Context and dependency injection, lifespans, the two protocol eras (handshake and sessionless 2026-07-28) and interactive tools, session state, providers, mounting, proxies and transforms (namespaces, tool search, code mode), middleware, background tasks, storage, telemetry, testing with the in-memory Client, server and client auth (JWT, remote OAuth, OAuth proxy, OIDC, client credentials), HTTP deployment and ASGI mounting, the fastmcp CLI and fastmcp.json, MCP Apps (Prefab UIs), OpenAPI and FastAPI generation, host integrations, skills over MCP, and upgrading from FastMCP 2/3 or the official SDK's `mcp.server.fastmcp`. Use when writing, reviewing, testing, securing or deploying an MCP server or client in Python. Not for MCP servers in other languages or for agent harnesses that consume MCP (see deepagents).
---

# FastMCP

FastMCP is the Python framework for the Model Context Protocol: decorate a function and it
becomes an MCP tool with a schema generated from type hints, validated inputs and
outputs, and any transport. The same package has an async `Client` and **apps** (tools that
return interactive UIs). Apache-2.0, maintained by Prefect.

Current line: **4.x** (4.2.9 released 2026-12-11; a 3.4.x maintenance line still ships).

## Which "FastMCP" is this?

| Import | What it is |
|---|---|
| `from fastmcp import FastMCP` | standalone FastMCP 2.x / 3.x / **4.x**: this skill |
| `from mcp.server.fastmcp import FastMCP` | FastMCP **1.0**, frozen inside the official `mcp` SDK v1; gone in SDK v2 |
| `from mcp.server.mcpserver import MCPServer` | the official SDK v2's own high-level server |

Always import from `fastmcp`. Tutorials mix the three; the import line tells you which one
an example is for. Moving from 1.0 is usually a one-line change (details in
[`references/upgrading.md`](references/upgrading.md)). Protocol types come from `mcp.types`
(an alias of `mcp_types`); their Python fields are snake_case in 4.x.

## The minimum

```python
from fastmcp import FastMCP, Context

mcp = FastMCP("Jobs")

@mcp.tool
async def search_jobs(query: str, limit: int = 20, ctx: Context | None = None) -> list[dict]:
    """Search open jobs by title or skill. Returns id, title, company, location."""
    if ctx:
        await ctx.info(f"searching {query!r}")
    return [...]

@mcp.resource("jobs://{job_id}")
def job(job_id: str) -> dict:
    """One job with its description."""
    return {...}

if __name__ == "__main__":
    mcp.run()                                  # stdio; mcp.run(transport="http", port=8000) for remote
```

Test it in-process, no network:

```python
from fastmcp import Client

async def test_search():
    async with Client(mcp) as client:          # in-memory transport
        result = await client.call_tool("search_jobs", {"query": "platform"})
        assert result.data
```

## Rules

1. **Pin an exact version.** FastMCP allows breaking changes in **minor** releases to keep
   up with the protocol (`fastmcp==4.2.9`, not `>=4`). 4.2 needs Python 3.11+.
2. **Curate tools; don't ship generated ones.** `FastMCP.from_openapi` / `from_fastapi` are
   for prototypes. A few task-shaped tools with clear names, docstrings and small results
   beat one tool per endpoint. Hide or reshape the rest with transforms.
3. **Design for both protocol eras.** FastMCP 4 serves the handshake protocols (up to
   2025-11-25) and the sessionless **2026-07-28** one from the same server; `Client`
   negotiates (`mode="auto"`). On modern connections `ctx.elicit()` raises: a tool that
   needs input returns `InputRequiredResult` and reads `ctx.input_responses` on the next
   call. Server-side sampling (`ctx.sample`) and `ctx.list_roots` are removed in 4.x.
4. **State lives in explicit primitives, not the connection.** `ctx.set_state` lasts one
   request. Across calls use `UserSession` (requires auth) or `SessionId` with a
   `SessionProvider`, backed by shared storage when there is more than one replica. Several
   replicas also need one shared `RequestStateSecurity` key (32+ bytes).
5. **No auth means an open endpoint.** `auth=None` is the default and auth only exists on
   HTTP. Pick: `JWTVerifier` for your own issuer, `RemoteAuthProvider` for IdPs with DCR,
   `OAuthProxy` / `OIDCProxy` for GitHub, Google, Azure and similar; `MultiAuth` to combine.
   Authorize per component with `auth=` checks (`require_scopes`, `require_roles`) or
   `AuthMiddleware`.
6. **Keep secrets encrypted at rest.** OAuth client storage and task snapshots hold tokens:
   wrap stores in `FernetEncryptionWrapper`, set `FASTMCP_TASKS_ENCRYPTION_KEY`, give
   `OAuthProxy` an explicit `jwt_signing_key`.
7. **Pick the layer by job.** Providers decide what exists (local, filesystem, mounted
   server, proxy, custom); transforms rename and reshape (namespaces, tool search, code
   mode); middleware enforces per-request policy (rate limits, errors, caching, logging).
   Deny in middleware by raising.
8. **Mounting into an ASGI app needs the lifespan.** `app = FastAPI(lifespan=mcp_app.lifespan)`
   with `mcp_app = mcp.http_app()`; FastAPI 0.133+. Behind a path prefix with OAuth, mount
   the well-known routes at the root.
9. **`fastmcp run` ignores `__main__`.** It imports the server object (`server.py:mcp`); do
   setup in the module, a lifespan, or a factory. Stdio servers get a minimal environment:
   pass secrets with `env=`.
10. **Watch the 4.x sharp edges.** httpx moved to httpx2 (old `except httpx.…` handlers go
    dead silently); background tasks need `fastmcp[tasks]` plus
    `mcp.add_extension(TasksExtension())`; since 4.2.9 a localhost server answers foreign
    Host/Origin headers with 421 (tunnels need `allowed_hosts`); client logging
    (`ctx.info` etc.) is deprecated in the 2026-07-28 spec and warns on modern connections.

## Worked example: an approval step on the modern protocol

Before (works only on handshake-era clients; raises on 2026-07-28 connections):

```python
@mcp.tool
async def delete_board(slug: str, ctx: Context) -> str:
    answer = await ctx.elicit(f"Delete {slug}?", response_type=bool)
    ...
```

After (one request per round; the client's elicitation handler drives the loop):

```python
from mcp.types import ElicitRequest, ElicitRequestFormParams, InputRequiredResult

@mcp.tool
async def delete_board(slug: str, ctx: Context) -> str | InputRequiredResult:
    answers = ctx.input_responses
    if answers is None:
        ask = ElicitRequestFormParams(
            message=f"Delete {slug}?",
            requested_schema={"type": "object",
                              "properties": {"confirm": {"type": "boolean"}},
                              "required": ["confirm"]},
        )
        return InputRequiredResult(
            result_type="input_required",
            input_requests={"confirm": ElicitRequest(method="elicitation/create", params=ask)},
        )
    reply = answers["confirm"]
    if reply.action != "accept" or not (reply.content or {}).get("confirm"):
        return "Not deleted."
    ...
    return f"Deleted {slug}."
```

The tool runs from the top each round, so keep everything before the question free of
side effects.

## Related

- [`deepagents`](../deepagents/SKILL.md): agents that consume MCP tools.
- [`skill`](../skill/SKILL.md): the SKILL.md format FastMCP serves with skills over MCP.
- [`owasp-asvs`](../owasp-asvs/SKILL.md), [`secure-reliable-systems`](../secure-reliable-systems/SKILL.md): OAuth, tokens, least privilege.
- [`openapi`](../openapi/SKILL.md): the specs `from_openapi` reads.
- [`structured-logging`](../structured-logging/SKILL.md), [`production-operations`](../production-operations/SKILL.md): telemetry and running the server.
- [`kubernetes`](../kubernetes/SKILL.md), [`container-images`](../container-images/SKILL.md): deploying HTTP servers.

## Where to look

| File | Covers |
|---|---|
| [`references/components.md`](references/components.md) | `FastMCP` options; tools (schemas, annotations, output schemas, return types, errors), resources and templates, prompts, completions, icons, pagination, versioning, visibility, fingerprinting |
| [`references/context.md`](references/context.md) | `Context` and dependency injection, lifespans, logging, progress, elicitation on both eras, the removal of sampling, session state, agent feedback |
| [`references/composition-and-transforms.md`](references/composition-and-transforms.md) | Providers, `mount()`, namespaces, proxies, tool transformation, tool search, code mode, prompts and resources as tools |
| [`references/middleware-and-operations.md`](references/middleware-and-operations.md) | Middleware hooks and built-ins, sessions, events, background tasks, storage backends, telemetry, extensions, skills over MCP, testing |
| [`references/auth.md`](references/auth.md) | Server auth options and when to use each, authorization checks, client auth (bearer, OAuth, client credentials, CIMD), security gotchas |
| [`references/deployment-and-cli.md`](references/deployment-and-cli.md) | Transports, `run()` and `http_app()`, ASGI mounting, scaling, `fastmcp.json`, settings, the gateway, the `fastmcp` CLI |
| [`references/clients.md`](references/clients.md) | `Client` and transport inference, results and errors, handlers, tasks, `ClientGroup`, client-only package, `fastmcp-remote` |
| [`references/apps.md`](references/apps.md) | MCP Apps: Prefab tools, `FastMCPApp`, generative UI, raw HTML apps, approval/choice/form/file-upload providers, host support |
| [`references/integrations.md`](references/integrations.md) | OpenAPI and FastAPI generation, MCP hosts and `mcp.json`, AI SDKs, identity-provider classes |
| [`references/upgrading.md`](references/upgrading.md) | The version story, telling versions apart, every upgrade path, what's new in 4.x, FAQ |

The docs themselves are an MCP server (`https://gofastmcp.com/mcp`) and also come as
`llms.txt` / `llms-full.txt`; append `.md` to any page URL for Markdown.

Checked against the docs of 2026-12-14 (fastmcp 4.2.9).
