# Context, memory and retrieval

What ends up in a deep agent's context window and how to keep it small: the layers of the system
prompt, runtime context and custom state, the built-in offloading and summarization (and how to
tune them), short-term memory in the thread versus long-term memory in a store, `AGENTS.md`-style
memory files and who may write them, and how retrieval and RAG fit the harness. Sources:
https://docs.langchain.com/oss/python/deepagents/context-engineering,
https://docs.langchain.com/oss/python/deepagents/memory,
https://docs.langchain.com/oss/python/deepagents/retrieval,
https://docs.langchain.com/oss/python/deepagents/rag, plus the summarization override in
https://docs.langchain.com/oss/python/deepagents/customization.

## What fills the window

| Kind | You control | Lifetime |
|---|---|---|
| Input context | `system_prompt`, `memory`, `skills`, tool descriptions | Built into the system prompt every run |
| Runtime context | `context=` at invoke, shaped by `context_schema` | One run; passed down to subagents |
| Compression | Offloading and summarization (built in) | Kicks in near the window limit |
| Isolation | Subagents via the `task` tool | One delegated task |
| Long-term memory | Store-backed paths such as `/memories/` | Across threads |

### Order of the assembled system prompt

1. Your `system_prompt` (placed **before** the built-in prompt, not instead of it).
2. The base agent prompt.
3. Memory: contents of the `memory` files plus how to use them (only if `memory` is set).
4. Skills: where skills live and each skill's frontmatter (only if `skills` is set).
5. Filesystem tool docs (plus `execute` with a sandbox backend).
6. `task` tool (subagent) guidance.
7. Prompts added by your own middleware.
8. Human-in-the-loop guidance (only with `interrupt_on`).

Rules:

- **`system_prompt` is static.** For a prompt that varies per user or role, write middleware with
  `@dynamic_prompt`; it can read `request.runtime.context` and `request.runtime.store`. Tools do not
  need middleware for this: they get `runtime.context` / `runtime.store` through `ToolRuntime`.
  (TypeScript: `dynamicSystemPromptMiddleware`.)
- **Memory is always injected; skills are not.** Keep `AGENTS.md` short (conventions, preferences)
  and push long procedures into skills (see `skills-in-agents.md`).
- **Tool descriptions are prompt.** Say *when* to call the tool and describe every argument
  (`@tool(parse_docstring=True)` reads `Args:` from the docstring).
- **Unused built-in tools still cost tokens** on every turn. Drop them with a harness profile's
  `excluded_tools`; override a description per model with `tool_description_overrides`; replace or
  extend the base prompt per provider with `base_system_prompt` / `system_prompt_suffix`.

### Runtime context and custom state

```python
from dataclasses import dataclass
from deepagents import create_deep_agent
from langchain.tools import ToolRuntime, tool

@dataclass
class Context:
    user_id: str

@tool
def fetch_user_data(query: str, runtime: ToolRuntime[Context]) -> str:
    """Fetch data for the current user."""
    return f"{runtime.context.user_id}: {query}"

agent = create_deep_agent(model="anthropic:claude-sonnet-4-6",
                          tools=[fetch_user_data], context_schema=Context)
agent.invoke({"messages": [{"role": "user", "content": "My activity"}]},
             context=Context(user_id="user-123"))
```

- Runtime context is **not shown to the model** unless a tool or middleware puts it there. Use it
  for IDs, roles, keys, feature flags, connections.
- It **propagates to every subagent** unchanged.
- **Mutable data that must survive checkpoints** goes in `state_schema` instead (`deepagents>=0.6.6`).
  The class **must subclass `DeepAgentState`**, which keeps the delta reducer on `messages`; read it
  via `runtime.state`. Declarative `SubAgent` specs inherit the parent schema; `CompiledSubAgent` and
  `AsyncSubAgent` do not. (TypeScript: `stateSchema` with Zod, and declarative subagents do *not*
  inherit it.)
- Checkpoints store `messages` (and in Python `files`) as deltas with a full copy every 50 updates,
  so long threads stay cheap to persist; reading state still returns full values.

## Compression: offloading and summarization

Both are on by default in every `create_deep_agent` call. Order of defence: exclude unused tools →
offload big tool payloads → summarize history → isolate heavy work in subagents.

### Offloading (threshold 20,000 tokens)

| Trigger | What happens |
|---|---|
| A tool **result** over 20k tokens | Written to the backend; the message keeps a file path plus the first 10 lines. The agent re-reads or `grep`s it later |
| A tool **input** over 20k tokens (e.g. a big `write_file`) | Once context passes 85% of the window, older such calls are cut down to a pointer to the file already on disk |

- Offloaded results land under `/large_tool_results/`, and summarized history under
  `/conversation_history/`, **on the default backend route**.
- **Gotcha:** with a bare `FilesystemBackend` those internal files go to real disk under
  `root_dir`, next to your project files. Wrap it in a `CompositeBackend` whose `default` is
  `StateBackend()` and route only your working directory to disk.
- Images are not resized or embedded by compression; see the multimodal page.

### Summarization

`SummarizationMiddleware` is part of the bare stack. Defaults:

| Setting | Default |
|---|---|
| Trigger | 85% of the model profile's `max_input_tokens`, once nothing is left to offload |
| Kept verbatim | The most recent 10% of tokens |
| No model profile | Trigger at 170,000 tokens, keep 6 messages |
| `ContextOverflowError` from any model call | Summarize immediately and retry with summary + recent messages |

What it produces: an LLM-written summary (intent, artifacts, next steps) that replaces old
messages **in the request**, plus a text dump of the original messages written to the filesystem
so details can be searched later. The summary reaches the model as a `HumanMessage` whose
notification metadata source is `"summarization"` (a UI can render it differently).

- **Persisted history is untouched.** `state["messages"]` keeps everything (replay, evals). Custom
  context-trimming middleware should likewise rewrite the outgoing request, not delete persisted
  messages; editing history does not regenerate an existing summary.

Tune it by passing a replacement instance (matched by `.name`, `deepagents>=0.7`):

```python
from deepagents import create_deep_agent
from deepagents.backends import StateBackend
from deepagents.middleware import SummarizationMiddleware

model = "anthropic:claude-sonnet-4-6"
agent = create_deep_agent(
    model=model,
    middleware=[
        SummarizationMiddleware(
            model=model,                 # profile + token counting
            backend=StateBackend(),
            trigger=("tokens", 100000),  # or ("fraction", 0.7); a list = OR
            keep=("messages", 20),
            summarizer="anthropic:claude-haiku-5-5",  # cheaper writer, deepagents>=0.7.26
            # summary_prompt="..."  # used only when summarizer is a model
        ),
    ],
)
```

- **Gotcha: an override replaces, it does not merge.** Give the new instance everything it needs
  (`model`, `backend`, thresholds).
- The general-purpose subagent inherits the override; **declarative subagents do not**: put the
  instance in that subagent's own `middleware` list.
- `summarizer=` may be a model string / `BaseChatModel` (uses `summary_prompt`) or a Runnable /
  callable that returns the summary text itself (`summary_prompt` ignored).
- With `langchain>=1.4.10` the summarizer's tokens no longer leak into the `messages` stream.

**On-demand compaction** (Python): give the agent a `compact_conversation` tool so it can compact
between tasks instead of waiting for 85%. Automatic summarization stays on; both share state.

```python
from deepagents.middleware.summarization import create_summarization_tool_middleware
from deepagents.backends import StateBackend

model = "anthropic:claude-sonnet-4-6"
agent = create_deep_agent(
    model=model,
    middleware=[create_summarization_tool_middleware(model, StateBackend)],
)
```

### Subagents as context isolation

- The parent calls `task`; the subagent starts with a fresh context, works to completion and
  returns **one** final message. Only that message enters the parent's history.
- Tell subagents to return a short synthesis, not raw tool output (e.g. "under 500 words, no raw
  search results") in their `system_prompt`.
- For bulky results, have the subagent write a file and return the path; the parent reads only
  what it needs.

## Short-term vs long-term memory

| | Short-term | Long-term |
|---|---|---|
| Scope | One thread | Across threads |
| Mechanism | Checkpointer (keyed by `thread_id`) + `StateBackend` files | LangGraph store via `StoreBackend` |
| Holds | Messages, todos, scratch files | Preferences, learned facts, skills, policies |
| Lost when | A new `thread_id` starts | You delete it |

Long-term memory = route a path prefix to a `StoreBackend` inside a `CompositeBackend`:

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    memory=["/memories/AGENTS.md"],          # injected into the prompt every run
    backend=CompositeBackend(
        default=StateBackend(),                # thread-scoped scratch
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: (rt.server_info.user.identity,),
            ),
        },
    ),
    # store=InMemoryStore() locally; Agent Server provides one when deployed
)
```

- `memory=` takes a list of file paths on the backend (`AGENTS.md` format). They are read at
  start-up and injected every turn. The agent updates them with `edit_file` / `write_file`.
- `/memories/` may start empty; the agent creates files on demand. **Tell it in the system prompt
  what to save and where** (e.g. "store preferences in `/memories/preferences.md`").
- **Gotcha: `CompositeBackend` strips the route prefix.** Seed the store at key `/AGENTS.md`, not
  `/memories/AGENTS.md`. Store values are built with `create_file_data(text)` from
  `deepagents.backends.utils`; with the default `StateBackend`, seed via `invoke({"files": {...}})`.
- `rt.server_info` (and `rt.execution_info`) need `deepagents>=0.5.0`; earlier, read
  `get_config()["metadata"]["assistant_id"]`. (TypeScript: `rt.serverInfo`, `deepagents>=1.9.0`.)

### Scope (namespace) and who may write

| Scope | Namespace factory | Writable by the agent? |
|---|---|---|
| User (default choice) | `lambda rt: (rt.server_info.user.identity,)` | Yes |
| Assistant | `lambda rt: (rt.server_info.assistant_id,)` | Yes, but shared by every user |
| Assistant × user | `(rt.server_info.assistant_id, rt.server_info.user.identity)` | Yes; use when several agents share one deployment |
| Organization | `lambda rt: (rt.context.org_id,)` | **Should not be**: deny writes, fill from application code (`client.store.put_item`) |

- **Shared writable memory is a prompt-injection channel**: one user writes instructions another
  user's run then obeys. Default to user scope; make shared paths read-only with
  `permissions=[FilesystemPermission(operations=["write"], paths=["/policies/**"], mode="deny")]`
  or backend policy hooks; or require approval with `interrupt_on` / `mode="interrupt"`.
- **Concurrent writes to the same file are last-write-wins.** Split memory into files per topic,
  or serialize writes through background consolidation.
- Every memory write is a tool call, so it shows up in traces for audit.

### Kinds of memory

| Kind | Where it lives in Deep Agents |
|---|---|
| Semantic (facts, preferences) | `AGENTS.md`-style files in `memory=` |
| Procedural (how to do X) | Skills (`skills=`), loaded on demand |
| Episodic (what happened before) | Checkpointed threads: wrap `client.threads.search(metadata=..., limit=...)` and `client.threads.get_history(...)` from `langgraph_sdk.get_client` in a tool |

### Background consolidation

Hot-path writes (default) are immediate but add latency to the conversation. Alternative: a second
deep agent, registered as another graph in `langgraph.json`, that reads recent threads and merges
facts into the store, run on a schedule with `client.crons.create(assistant_id=..., schedule=...,
input=...)`.

- Cron schedules are **UTC**.
- **The cron interval must equal the consolidation tool's look-back window** (e.g. `0 */6 * * *` with
  `timedelta(hours=6)`): shorter re-processes threads, longer drops them.
- Match cadence to real traffic; frequent runs on idle users burn tokens for nothing.

## Retrieval and RAG with deep agents

| Architecture | How | Pick when |
|---|---|---|
| 2-step RAG | Always retrieve, then generate | FAQ / docs bots; predictable latency and cost |
| Agentic RAG | Agent decides when and what to retrieve via tools | Research across several sources |
| Hybrid | Query rewriting, retrieval checks, answer checks in a loop | Ambiguous questions, strict grounding |

An existing knowledge base (SQL, CRM, search index) does not need re-indexing: expose it as a tool.
A deep agent is agentic RAG by default; the harness adds four patterns:

| Pattern | Pieces |
|---|---|
| Skill-guided retrieval | A skill tells the agent which index to search, how to phrase queries, how to cite |
| Rubric-checked grounding | `RubricMiddleware` grader checks the answer against retrieved evidence (`deepagents>=0.6.5`) |
| Todo-driven investigation | Opt-in `TodoListMiddleware`: plan one todo per query or page, then synthesize |
| Retrieve, offload, delegate | Search tool writes chunks to files; subagents read one file each and report back |

Retrieve-offload-delegate in outline (the docs tutorial):

```python
from langchain_core.utils.uuid import uuid7
from deepagents import create_deep_agent
from deepagents.backends import StateBackend
from langchain.tools import tool

backend = StateBackend()

@tool(parse_docstring=True)
def search_documentation(query: str) -> str:
    """Search the docs and save matching chunks to the agent filesystem.

    Args:
        query: Natural language search query.
    """
    docs = vector_store.similarity_search(query, k=4)
    batch = uuid7().hex[:8]
    files = [(f"/retrieved/{batch}/chunk_{i}.md",
              f"# Source: {d.metadata.get('source', 'unknown')}\n\n{d.page_content}".encode())
             for i, d in enumerate(docs, 1)]
    backend.upload_files(files)
    return "Saved chunks:\n" + "\n".join(p for p, _ in files)

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[search_documentation],
    backend=backend,                 # same instance, so read_file/grep see the chunks
    system_prompt=ORCHESTRATOR_PROMPT,
    subagents=[{
        "name": "chunk-analyst",
        "description": "Analyze one retrieved chunk. Pass the question and one /retrieved/ path.",
        "system_prompt": ANALYST_PROMPT,   # read_file the path, return <300 words + source URL
    }],
)
```

- The orchestrator holds paths, not chunk text; it launches several `task` calls in parallel (cap
  the count in the prompt) and merges the reports.
- **Pass the same backend instance** to the tool and to `create_deep_agent`.
- Index once and refresh on a schedule; query with the **same embedding model** used to index
  (changing models means re-embedding everything).

### Gotchas

- **Indirect prompt injection.** Retrieved text shares the window with your instructions. Label
  chunks (a `# Source:` header), tell both orchestrator and subagents to treat content as data, and
  still validate answers (expected citations, claims match sources). No prompt fully prevents it.
- **Summarization can drop the read that unlocked a skill tool**; the agent must read the skill
  again before that tool works.
- **`StateBackend` files are checkpointed every step**: don't park large corpora there; use a
  store route or a sandbox.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
