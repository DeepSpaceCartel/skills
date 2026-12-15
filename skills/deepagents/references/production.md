# Production, evaluation and worked patterns

Taking a deep agent from a local script to a served system: where it runs, which checkpointer and
store to use, multi-tenancy and auth, sandboxes and secrets, guardrails and cost limits, the
recursion limit, tracing; then grading output with `RubricMiddleware`, what the published
benchmarks say, and three short recipes distilled from the docs tutorials. Sources:
https://docs.langchain.com/oss/python/deepagents/going-to-production,
https://docs.langchain.com/oss/python/deepagents/fault-tolerance,
https://docs.langchain.com/oss/python/deepagents/rubric,
https://docs.langchain.com/oss/python/deepagents/benchmarks,
https://docs.langchain.com/oss/python/deepagents/deep-research,
https://docs.langchain.com/oss/python/deepagents/data-analysis,
https://docs.langchain.com/oss/python/deepagents/content-builder; Postgres savers from
https://docs.langchain.com/oss/python/langgraph/persistence and
https://docs.langchain.com/oss/python/langgraph/add-memory.

## Where it runs

| Option | You get | You own |
|---|---|---|
| LangSmith Managed Agents (public beta; Cloud, BYOC, self-hosted LangSmith ≥ v0.18) | Same harness; project of files (`instructions.md`, `skills/`, `agent.py`) run with `mda dev` / `mda deploy` | Agent definition only |
| Custom LangSmith Agent Server | Threads, runs, store, checkpointer, custom auth, webhooks, cron, tracing, MCP/A2A exposure | `langgraph.json`, your graph, auth handlers |
| Self-hosted SDK, your own server | Nothing beyond the library | Checkpointer, store, auth, scaling, tracing |

`langgraph.json` (used by `langgraph dev` locally and `langgraph deploy`):

```json
{
  "dependencies": ["."],
  "graphs": { "agent": "./agent.py:agent" },
  "env": ".env"
}
```

- A `graphs` entry may point at a compiled graph or at a function; **a function is a graph
  factory** called per run with the config. Factories get a `RunnableConfig`, not a full `Runtime`
  (no `server_info`): read `config["configurable"]["thread_id"]` / `["assistant_id"]`.
- Make factories `async` when they provision anything (sandboxes, MCP connections).
- Extra graphs (e.g. a memory-consolidation agent) are more entries in `graphs`.

## Invocation: `thread_id` plus `context`

```python
config = {"configurable": {"thread_id": str(uuid7())}}   # one conversation
agent.invoke({"messages": [...]}, config=config, context=Context(user_id="user-123"))
```

- `thread_id` selects checkpointed history; a new id starts fresh. `context` is per-run data for
  tools and middleware. They are independent; send both on every call.
- Through the SDK: `client.threads.create()`, then `client.runs.stream(thread_id, "agent",
  input=..., context=..., stream_mode="updates")`.

## Checkpointer and store

| Need | Checkpointer | Store |
|---|---|---|
| Tests, notebooks | `InMemorySaver()` / `MemorySaver()` (lost on restart) | `InMemoryStore()` |
| Local single-process dev | `SqliteSaver` | `InMemoryStore()` |
| Agent Server / Managed Agents | Provided, persistent: **pass none** | Provided: **pass none** |
| Self-hosted production | `PostgresSaver` / `AsyncPostgresSaver` | `PostgresStore` / `AsyncPostgresStore` |

```python
# pip install "psycopg[binary,pool]" langgraph-checkpoint-postgres
from langgraph.checkpoint.postgres import PostgresSaver
from langgraph.store.postgres import PostgresStore

with (PostgresStore.from_conn_string(DB_URI) as store,
      PostgresSaver.from_conn_string(DB_URI) as checkpointer):
    # store.setup(); checkpointer.setup()   # once, before first use
    agent = create_deep_agent(model=..., checkpointer=checkpointer, store=store,
                              backend=...)  # StoreBackend routes read this store
```

Rules and gotchas:

- **Call `setup()` once** (from one process) before serving traffic; it creates tables and runs
  migrations. Async variants live in `.aio`.
- **Keep `thread_id` under 255 characters** with Postgres (use a UUID).
- **Checkpoints grow without bound**: prune old ones on a schedule.
- `StateBackend` files are written into every checkpoint: keep large files out of it.
- Interrupts (`interrupt_on`, `mode="interrupt"` permissions), `thread_limit` call caps, rubric
  persistence and skill caching per thread all **depend on a checkpointer**.
- **Skills and memory differ by environment:** with no checkpointer, skills reload every run; on
  Agent Server they load once per thread (reset `skills_metadata` to `None` to reload).
- TypeScript: delta-encoded `messages` need `@langchain/langgraph-checkpoint` ≥ 1.2.0, Postgres
  saver ≥ 1.1.3 (run `setup()` after upgrading), SQLite saver ≥ 1.1.0; don't downgrade
  `@langchain/langgraph` below 1.5.1 once delta threads exist.

Durability comes free with a checkpointer: a crashed run resumes from its last step, interrupts can
wait for days, and every step is a time-travel point.

## Files and code execution

| Backend | Use in production? |
|---|---|
| `StateBackend` (default) | Yes: per-thread scratch |
| `StoreBackend` (namespace factory) | Yes: cross-thread files, memories, skills |
| `CompositeBackend` | Yes: scratch by default, store routes for `/memories/`, `/skills/` |
| `ContextHubBackend("my-agent")` (Python) | Yes: files in a LangSmith Hub repo, no separate store |
| `FilesystemBackend`, `LocalShellBackend` | **No**: they touch the host directly |
| Sandbox backends (`LangSmithSandbox`, Daytona, E2B, Modal, Runloop, AgentCore) | Yes, when the agent must run code (`execute`) |

Sandbox lifetime:

| Scope | Key | Fits |
|---|---|---|
| Per thread (most common) | `thread_id` → sandbox name, idle TTL (e.g. `idle_ttl_seconds=3600`) | Each conversation starts clean |
| Per assistant | `assistant_id` → sandbox name | Expensive setup (cloned repo, deps) shared by all threads; **reset it periodically**, it accumulates state |

- Move files across the boundary with `upload_files()` / `download_files()`: seed inputs, skills
  and memories before the run (`before_agent`), pull artifacts and updated memories after
  (`after_agent`).
- **Never put secrets in the sandbox** (env vars or files): the agent can read them. Use the
  LangSmith sandbox auth proxy (`proxy_config.rules[]` with `match_hosts` and `inject_headers`
  referencing `${WORKSPACE_SECRET}`), or keep the credential in a host-side tool.

## Multi-tenancy and auth

| Layer | Mechanism |
|---|---|
| End-user identity | Agent Server custom authentication; identity appears as `rt.server_info.user.identity` |
| Access to threads, assistants, store namespaces | Authorization handlers: tag owner metadata, return filters, deny with 403 |
| Team access to deployments | LangSmith RBAC (Workspace Admin / Editor / Viewer; custom roles on Enterprise) |
| Acting as the user on third-party APIs | Tool Gateway OAuth for MCP tools (returns a sign-in link until the user connects) |
| Org-wide keys | Workspace secrets (env vars at runtime) |

- Data isolation is decided by **namespace factories** on `StoreBackend` and by sandbox scoping;
  default memory to per-user and make shared paths read-only (see `context-and-memory.md`).
- Permissions are evaluated in declaration order; **first match wins**.
- PII: `PIIMiddleware("email", strategy="redact", apply_to_input=True)`; strategies `redact`,
  `mask`, `hash`, `block` (from `langchain.agents.middleware`).

## Cost and runaway control

| Lever | How |
|---|---|
| Cap model calls | `ModelCallLimitMiddleware(run_limit=50)`; `thread_limit=` for a whole conversation (needs a checkpointer) |
| Cap tool calls | `ToolCallLimitMiddleware(run_limit=200)` |
| Retry transient errors | `ModelRetryMiddleware(max_retries=3, backoff_factor=2.0, initial_delay=1.0)`, `ToolRetryMiddleware(max_retries=..., tools=[...], retry_on=(...))` |
| Tool errors back to the model | `ToolErrorMiddleware(on_error)` |
| Outage or refusal | `ModelFallbackMiddleware("<model>")`; the built-in `ModelRefusalMiddleware` raises `ModelRefusalError` after fallbacks |
| Cheaper compaction / grading | `SummarizationMiddleware(summarizer=...)`; a small grader model in `RubricMiddleware` |
| Smaller prompts | Harness profile `excluded_tools`; short memory; skills instead of long prompts |
| Prompt cache | On by default for Anthropic and Bedrock; `AnthropicPromptCachingMiddleware(ttl="1h")` for long gaps; avoid reloading skills needlessly |
| Fan-out | State the max parallel subagents and delegation rounds in the orchestrator prompt |

All of these middleware import from `langchain.agents.middleware` and go in `middleware=[...]`.

**Recursion limit.** Deep Agents defaults to **10,000** graph steps, enough for most multi-subagent
runs. Override per run with `config={"recursion_limit": N}` (from a UI:
`stream.submit(input, {config: {recursion_limit: 10000}})`). Raise it for deep delegation trees;
bound spend with the call-limit middleware above rather than by lowering it.

## Observability and async

- Tracing: `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY`. LangSmith Cloud deployments trace
  automatically to a project named after the deployment. Traces show every tool call, including
  memory writes, skill reads and subagent delegations.
- Async everywhere on a server: async tools, async middleware hooks (`abefore_agent` and the other
  `a`-prefixed variants), `ainvoke` / `astream`, async graph factories.
- Frontend: `useStream` from `@langchain/react`; the run continues server-side if the client drops,
  and the hook reconnects up to `maxReconnectAttempts` (5) times.

## Evaluating: `RubricMiddleware` (Python, `deepagents>=0.6.5`)

Runtime LLM-as-judge: after the agent answers, a grader sub-agent checks the transcript against a
rubric and, if needed, sends per-criterion feedback back for another pass.

```python
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    middleware=[RubricMiddleware(
        model="anthropic:claude-haiku-4-5",  # grader; often cheaper
        tools=[run_test_suite],              # optional evidence-gathering tools
        max_iterations=3,
        on_evaluation=lambda ev: print(ev["iteration"], ev["result"]),
    )],
    checkpointer=InMemorySaver(),
)
agent.invoke(
    {"messages": [{"role": "user", "content": "Write find_duplicates(lst)."}],
     "rubric": "- All tests pass in run_test_suite\n- Function is named find_duplicates"},
    config={"configurable": {"thread_id": "t1"}},
)
```

| Argument | Default | Note |
|---|---|---|
| `model` | required | Grader model (string or `BaseChatModel`) |
| `system_prompt` | built-in grader prompt | Custom grading instructions |
| `tools` | `None` | Without tools the grader judges from the transcript alone |
| `max_iterations` | `3` | Positive integer |
| `on_evaluation` | `None` | Called with a `RubricEvaluation` after every pass |

| Verdict | Loops? |
|---|---|
| `satisfied` | No |
| `needs_revision` | Yes, feedback injected as a `HumanMessage` (notification source `"rubric_grader"`) |
| `max_iterations_reached` | No |
| `failed` (rubric malformed or ungradable) | No |
| `grader_error` (grader raised) | No |

- **No `rubric` key in the input → the middleware does nothing.**
- `RubricEvaluation` fields: `grading_run_id`, `iteration` (0-based), `result`, `explanation`,
  `criteria` (`{name, passed}` or `{name, passed: false, gap}`).
- **Gotcha:** at the cap the callback still sees `result: "needs_revision"`; the terminal
  `max_iterations_reached` is only in private state `_rubric_status` (also `_rubric_evaluations`,
  `_rubric_iterations`). Branch on those after `invoke`.
- **Exceptions in `on_evaluation` are logged and swallowed**: don't use it for control flow.
- Live events: `stream(..., stream_mode="custom", version="v2")` emits `rubric_evaluation_start`
  and `rubric_evaluation_end`.
- With a checkpointer and the same `thread_id`, the rubric carries over to later calls until you
  pass a new one; an interrupted grading run resumes.
- Offline evaluation (datasets, evaluators) is LangSmith's job; the rubric is for in-run quality.

## Benchmarks (published 2026-12-14)

| Benchmark | Kind | Setup |
|---|---|---|
| Terminal-Bench 4.0 (CPU-only) | Coding in a terminal | 56–58 tasks per model |
| Terminal-Bench Science 0.1 | Scientific coding | 41-task subset that separates harnesses (may overstate gaps) |
| APEX-Agents 1.1 | Banking, law, consulting | 48 tasks; pass = every rubric criterion met |
| Harvey LAB | Legal analysis, drafting, review | 40 sampled tasks; score = fraction of criteria met |

Deep Agents ran `create_deep_agent` with a local shell backend, a web search tool, no custom
prompt, plus model retries and cache keep-alive, against Claude Code, Codex and Pi, three trials per
task, medium reasoning. The claim: competitive with each provider's native harness, often cheaper
for a similar score, and works on open-weight models without tuning. Compare harnesses only within
one model; differences under ~5 points are noise.

## Recipes from the tutorials

**Deep research** (orchestrator + researcher subagent):

- `create_deep_agent(model, tools=[tavily_search], system_prompt=INSTRUCTIONS,
  subagents=[{"name": "research-agent", "description": ..., "system_prompt": ..., "tools":
  [tavily_search]}], middleware=[TodoListMiddleware()])`. **Planning (`write_todos`) is opt-in**:
  add `TodoListMiddleware` from `langchain.agents.middleware`.
- Workflow prompt: plan todos → save the question to `/research_request.md` → delegate (never search
  itself) → merge citations, one number per URL → write `/final_report.md` → re-read the request to
  verify coverage.
- Delegation prompt: default to **one** subagent; parallelize only for explicit comparisons or
  clearly separate parts; cap parallel units and rounds (`{max_concurrent_research_units}`,
  `{max_researcher_iterations}`, both 3); several `task` calls in one turn run in parallel.
- The search tool fetches full pages (Tavily for URLs, then HTTP + markdownify), not snippets.

**Data analysis** (sandbox + artifacts):

- Backend: a sandbox (e.g. `LangSmithSandbox(sandbox=SandboxClient().create_sandbox())`); local
  shell only for trusted development.
- Seed data with `backend.upload_files([("/root/data/sales_data.csv", csv_bytes)])`.
- Delivery tool runs on the host: `backend.download_files([path])` then post to Slack, so **the Slack
  token never enters the sandbox**.
- `create_deep_agent(..., tools=[slack_send_message], backend=backend,
  checkpointer=InMemorySaver(), middleware=[TodoListMiddleware()])`; stream with
  `stream_mode="updates"`.

**Content builder** (memory + skills + subagent from files):

- `create_deep_agent(memory=["./AGENTS.md"], skills=["./skills/"], tools=[generate_cover,
  generate_social_image], subagents=load_subagents(EXAMPLE_DIR / "subagents.yaml"),
  backend=FilesystemBackend(root_dir=EXAMPLE_DIR))`.
- `AGENTS.md` holds the always-on brand voice; `skills/blog-post/` and `skills/social-media/` hold
  the format playbooks, loaded only for the matching request.
- `subagents.yaml` defines a `researcher` with its own cheaper `model`, `web_search` tool, and an
  instruction to **write findings to a file path given in the task** (the parent passes the path).
- `load_subagents` is the example's own helper, not a library function. `FilesystemBackend` here is
  for local use; swap it for store/sandbox backends before deploying.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
