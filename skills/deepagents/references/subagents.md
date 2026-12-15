# Subagents

How a deep agent hands work to other agents: the `task` tool and the built-in `general-purpose`
subagent, custom subagents as dicts or compiled graphs, isolated versus forked context, what comes
back to the parent, async (background) subagents on an Agent Protocol server, and dynamic
subagents dispatched from interpreter code. Sources:
https://docs.langchain.com/oss/python/deepagents/subagents,
https://docs.langchain.com/oss/python/deepagents/async-subagents,
https://docs.langchain.com/oss/python/deepagents/dynamic-subagents.

## Subagent or tool?

The point of a subagent is to keep the coordinator's context small: the subagent burns its own
context on searches, file reads and tool output, and the parent sees one result.

| Situation | Use |
|---|---|
| One call, one answer (a lookup, a write) | A plain tool |
| Many steps whose intermediate output the parent doesn't need | A sync subagent |
| A domain that needs its own prompt, tools, model or skills | A custom sync subagent |
| The parent must keep the intermediate steps in its own history | Do the work in the parent |
| Continue work the parent already started (it has the findings) | A forked subagent (`mode: "fork"`) |
| Long-running, parallel, steerable or cancellable while the user keeps chatting | An async subagent |
| Many independent units (every file, every ticket), votes, tournaments | Dynamic subagents (interpreter) |

Overhead matters: a subagent is a full agent loop with its own model calls. Don't wrap a
single-step job in one.

## The `task` tool and `general-purpose`

- The coordinator delegates by calling `task` with `subagent_type` (the subagent's `name`) and
  `description` (the instructions). It can emit several `task` calls in one turn; they run in
  parallel and the coordinator waits for all of them (sync).
- A synchronous `general-purpose` subagent is always added unless you pass a sync subagent with
  that exact name. It uses its own default prompt, the parent's tools and model, and **inherits
  the parent's skills** (custom subagents don't). Use it for context isolation without
  specialisation.
- **Replace it:** put `{"name": "general-purpose", ...}` in `subagents`; your spec wins entirely.
- **Rename or re-prompt it:** set `general_purpose_subagent=GeneralPurposeSubagentProfile(...)`
  on the active harness profile.
- **No delegation at all:** set `GeneralPurposeSubagentProfile(enabled=False)` on the profile
  **and** pass no sync subagents. `SubAgentMiddleware` (and with it `task`) is attached only when
  at least one sync subagent exists.
- **Gotcha:** don't list `SubAgentMiddleware` in `excluded_middleware` to switch delegation off;
  it raises `ValueError`. Async subagents use their own middleware and are unaffected.

## Dict subagents (`SubAgent`)

`subagents=` takes a list of dicts (the `SubAgent` spec), `CompiledSubAgent` objects and
`AsyncSubAgent` specs.

| Key | Required | Inherits from parent? | Notes |
|---|---|---|---|
| `name` | yes | — | What `task` is called with; also the `lc_agent_name` metadata on its runs and messages |
| `description` | yes | — | The coordinator picks a subagent by this text; make it specific and action-oriented |
| `system_prompt` | yes for `"isolated"` | no | Tool-use guidance and output format belong here. In fork mode it is appended to the task message instead |
| `mode` | no | — | `"isolated"` (default) or `"fork"` |
| `tools` | no | yes | Setting it **replaces** the inherited list, it does not add to it |
| `model` | no | yes | `"provider:model"` string or a chat model object |
| `middleware` | no | no (isolated) | Added to the subagent stack; same `.name` as a default replaces it in place |
| `interrupt_on` | no | yes | Overrides the parent's map for this subagent; needs a checkpointer |
| `skills` | no | no | Skill source paths; gives the subagent its own `SkillsMiddleware`, state isolated both ways |
| `response_format` | no | no | Pydantic model, `ToolStrategy(...)`, `ProviderStrategy(...)` or a raw schema |
| `permissions` | no | yes | A list of `FilesystemPermission`; when set it **replaces** the parent's rules |

TypeScript: camelCase keys (`systemPrompt`, `interruptOn`, `responseFormat`) and `createDeepAgent`.

```python
from deepagents import create_deep_agent

research_subagent = {
    "name": "research-agent",
    "description": "Researches one question in depth and returns a short cited summary",
    "system_prompt": "You are a researcher. Return at most 300 words with sources.",
    "tools": [internet_search],          # only what it needs
    "model": "openai:gpt-6.1-sol",       # optional; defaults to the parent's
}

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[research_subagent],
)
```

To restrict a subagent's filesystem tools separately from the parent, put a
`FilesystemMiddleware` instance with a `tools` allowlist in its `middleware`.

## Compiled subagents (`CompiledSubAgent`)

For a graph you built yourself (`create_agent` or a LangGraph `StateGraph`):

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Sets `lc_agent_name` on its runs, **not** the `name` on its `AIMessage`s |
| `description` | yes | As for dicts |
| `runnable` | yes | An already compiled graph (`.compile()` called) |
| `mode` | no | `"isolated"` or `"fork"`; the graph keeps its own system prompt in both |

```python
from deepagents import CompiledSubAgent, create_deep_agent
from langchain.agents import create_agent

analyzer_graph = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[],
    system_prompt="You analyse datasets...",
    name="data-analyzer",                # same name so messages carry it too
)

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[CompiledSubAgent(
        name="data-analyzer",
        description="Runs multi-step analysis on a dataset",
        runnable=analyzer_graph,
    )],
)
```

- **A custom `StateGraph` must have a `messages` state key.**
- Compiled and async subagents **don't inherit the parent's `state_schema`**; compile them with a
  compatible schema if they need the same fields. Dict specs do inherit it.

## Isolated versus forked context

| | `"isolated"` (default) | `"fork"` |
|---|---|---|
| Sees | Only the `description` passed to `task` | The parent's effective history (compacted if the parent was summarised), then a continuation preamble and the task |
| System prompt | Its own `system_prompt` | The parent's, unchanged; its own `system_prompt` rides in the task message |
| Skills | Its own `skills` | The parent's; setting `skills` is **rejected** |
| Middleware | Not the parent's custom middleware | Inherits the parent's custom middleware; same `.name` replaces |
| Can call `task` | Yes | **No**, it must finish the work itself |
| `response_format` | Its own | **Not inherited**; set it on the fork |

- Forking needs `deepagents>=0.7.13` and is **beta**; fork `system_prompt` delivery in the task
  message needs `>=0.7.35`.
- The fork does not copy checkpoint history; it gets state prepared for the call, with
  parent-only fields left out, and answers as an ordinary tool result.
- **Prompt cache:** a fork can reuse the parent's cached prefix. Keep its tools and model the same
  as the parent's; changing tools or rewriting the inherited system message (in a
  `wrap_model_call` hook via `request.override(system_message=...)`) shortens the shared prefix.

## What comes back

- **Default:** the text of the subagent's last message becomes the `ToolMessage` content of the
  `task` call. Intermediate tool calls never reach the parent.
- **`response_format` set:** the structured result is serialised to JSON as the `ToolMessage`
  content (`deepagents>=0.5.3`).
- **Refusal:** the parent gets a short "the subagent stopped because a model refused" result (for
  Anthropic models, with its category) instead of an empty answer; if the subagent raised
  `ModelRefusalError`, its state changes are discarded (`>=0.7.33`). The **main** agent's own
  refusal raises `ModelRefusalError` unless a `ModelFallbackMiddleware` catches it first.
- **Checkpoint namespace:** with a checkpointer, the `task` `ToolMessage` carries
  `artifact.checkpoint_ns`, where the subagent's history is stored (`>=0.7.36`).
- **Metadata:** every subagent run has `lc_agent_name` (its name) and `lc_subagent_tool_call_id`
  (the `task` call that spawned it, `>=0.7.33`). Filter LangSmith runs on either.

## Runtime context

- Context passed to the parent's `invoke(..., context=...)` reaches every subagent and its tools
  through `runtime.context` (declare `context_schema=` on `create_deep_agent`).
- All subagents get the **same** context. For per-subagent settings, namespace the keys
  (`"researcher:max_depth"`) or give each subagent its own field on the context type.
- A tool shared between agents can branch on the caller:
  `runtime.config.get("metadata", {}).get("lc_agent_name")`.

## Async subagents

Background tasks that return a task ID at once; the supervisor keeps talking to the user. They
run on their own thread on an Agent Protocol server (LangSmith Agent Server or self-hosted).

```python
from deepagents import AsyncSubAgent, create_deep_agent

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[
        AsyncSubAgent(name="researcher", description="Gathers and synthesises sources",
                      graph_id="researcher"),                       # no url: in-process ASGI
        AsyncSubAgent(name="coder", description="Writes and reviews code",
                      graph_id="coder", url="https://coder.example.com"),  # HTTP
    ],
)
```

| Field | Default | Meaning |
|---|---|---|
| `name`, `description` | required | As for sync subagents |
| `graph_id` | required | Graph or assistant ID on the server; for LangGraph it must be in `langgraph.json` |
| `url` | none (ASGI) | Set to call a remote server over HTTP |
| `headers` | — | Extra request headers (custom auth on self-hosted servers) |
| `mode` | `"isolated"` | `"fork"` copies the parent's conversation, as it stands at launch, into the first run (experimental) |
| `update_strategy` | `"interrupt"` | `"enqueue"` queues a follow-up behind the active run (`>=0.7.30`, beta) |
| `webhook` | — | URL Agent Server calls when a run of this subagent finishes (`>=0.7.30`) |
| `notify_parent` | `True` | Whether a finished or failed task may wake an idle supervisor |

`AsyncSubAgentMiddleware` gives the supervisor five tools: `start_async_task`,
`check_async_task`, `update_async_task`, `cancel_async_task`, `list_async_tasks`.

- **Task ID = the subagent's thread ID.** Task records live in the `async_tasks` state channel,
  so they survive history summarisation.
- **Update** opens another run on the task's thread; unless `update_strategy="enqueue"`, the active run is interrupted first.
  **Cancel** calls `runs.cancel()` and marks the task `"cancelled"`.
- **Statuses:** terminal are `success`, `error`, `timeout`, `cancelled`, `interrupted`; `waiting`
  means the subagent paused for input (`>=0.7.26`, beta).
- **Notifications (Agent Server only):** finished, failed and waiting tasks reach the supervisor
  as a `HumanMessage` whose notification metadata has `source == "async_subagent"` and a
  `TaskEvent` in `data`; read it with `get_notification_metadata`. Only deep-agent subagents on
  the **same deployment** wake an idle supervisor; a `waiting` task never wakes it.
- **Waiting tasks are for the user,** not the supervisor. Your app resumes them on the
  subagent's thread: `client.runs.create(task_id, graph_id, command={"resume": {interrupt_id: answer}})`.
  Sending an update to a `waiting` task throws its open question away.
- **Results through your app:** set `webhook` and `notify_parent=False`.
- Subagent threads carry `metadata={"parent_thread_id": ...}`; check access before trusting it,
  since anyone with thread access can edit metadata.
- **Transport:** omit `url` (ASGI, same `langgraph.json`, recommended) or set it (HTTP, auth from
  `LANGSMITH_API_KEY` / `LANGGRAPH_API_KEY`) for independent scaling. Mixing both is fine.
- **Local dev:** each active run takes a worker slot (supervisor + 3 tasks = 4).
  Run `langgraph dev --n-jobs-per-worker 10` or launches queue.

## Dynamic subagents

With interpreter middleware attached, the agent can dispatch subagents from JavaScript inside
the interpreter's `eval` tool: loops, branches, parallel batches, then combine results in code.

```python
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware   # pip install "deepagents[quickjs]"

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[{"name": "reviewer",
                "description": "Reviews code for security issues, citing lines and severity",
                "system_prompt": "Report issues with line numbers and severity."}],
    middleware=[CodeInterpreterMiddleware(ptc=["glob"])],    # ptc: tools callable from code
)
agent.invoke({"messages": [{"role": "user",
    "content": "Run a workflow that reviews every file in src/routes/ and summarizes the top risks."}]})
```

- Needs `langchain-quickjs>=0.2.0` and Python 3.11+. On by default whenever subagents and the
  interpreter are both present; `CodeInterpreterMiddleware(subagents=False)` turns it off.
- The in-interpreter `task()` takes **camelCase** keys even from a Python agent: `description`,
  `subagentType`, optional `responseSchema` (then the result is already an object, no
  `JSON.parse`).
- There is no flag per call; the agent chooses. The word **"workflow"** in the request nudges it
  toward code dispatch; phrase single delegations plainly.
- Calling tools from code (programmatic tool calling) is off until you allowlist tools with `ptc=`.
- Patterns the agent writes: classify-and-act, fan-out-and-synthesize, adversarial verification
  (majority of verifiers), generate-and-filter, tournament, loop until no new findings.
- **Gotcha — approvals bypassed:** `task()` runs inside an `eval` call, not through the tool-call
  path, so the parent's `interrupt_on` is **not** applied per dispatch. Gate `eval` itself if
  orchestration needs approval.

## Common mistakes

- **Vague descriptions** ("does finance stuff"): the coordinator does the work itself or picks the
  wrong subagent. Say what it does and when to use it; make sibling descriptions clearly distinct.
- **Coordinator never delegates:** tell it in its `system_prompt` to use `task` for complex work.
- **Context still bloats:** have subagents return summaries, and write bulky raw data to files
  (for example `/data/...`) instead of returning it.
- **Too many tools:** give each subagent only what it needs; remember `tools` replaces, not extends.
- **Expecting skills to inherit:** only `general-purpose` inherits them; give others `skills=`.
- **Expecting middleware, prompt or skills to flow into isolated subagents:** they don't.
- **`interrupt_on` without a checkpointer:** the pause can't be resumed (see
  [human-in-the-loop.md](human-in-the-loop.md)).
- **Async supervisor polling** `check_async_task` right after launch: wasteful on Agent Server,
  which notifies; reinforce in the prompt. Also tell the model never to shorten task IDs and to
  re-check rather than repeat a stale status.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
