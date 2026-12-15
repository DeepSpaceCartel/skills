# Streaming and frontend

Getting live output out of a deep agent and its subagents: the stream modes, subgraph streaming
and namespaces, chunk shapes, interrupts in a stream, the deprecated event-streaming API, and the
React (`useStream`) patterns for subagent cards, a todo list and a sandbox-backed IDE. Sources:
https://docs.langchain.com/oss/python/deepagents/streaming,
https://docs.langchain.com/oss/python/deepagents/event-streaming,
https://docs.langchain.com/oss/python/deepagents/frontend/overview,
https://docs.langchain.com/oss/python/deepagents/frontend/subagent-streaming,
https://docs.langchain.com/oss/python/deepagents/frontend/todo-list,
https://docs.langchain.com/oss/python/deepagents/frontend/sandbox.

## Rules first

- **Use `agent.stream(...)` with stream modes** for new code. `stream_events` is deprecated.
- **Pass `subgraphs=True`** to see anything from subagents (tokens, steps, custom events). Without
  it you get the coordinator only. Exception: interrupts from subagents reach the parent's
  `updates` stream either way.
- **Pass `version="v2"`** to get uniform dict chunks (`type`, `ns`, `data`); otherwise the shape
  changes with the number of modes (table below).
- **Route by namespace, label by metadata:** `ns` says *where* in the tree a chunk came from;
  `lc_agent_name` in `messages` metadata says *which* agent.

## Stream modes

| `stream_mode` | Chunk data | Use for |
|---|---|---|
| `"updates"` | `{node_name: state_delta}` after each step | Progress, finished subagents, `__interrupt__` |
| `"messages"` | `(token, metadata)` | LLM tokens, tool-call chunks, tool results |
| `"custom"` | Whatever a tool wrote with `get_stream_writer()` | Your own progress events |
| a list, e.g. `["messages", "updates"]` | Each chunk tagged with its mode | Tokens and interrupts together |

## Namespaces and node names

| `ns` | Source |
|---|---|
| `()` | The coordinator |
| `("tools:<task_id>",)` | A subagent started by the coordinator's `task` tool |

- **Gotcha:** `<task_id>` is the ID of the `tools` node task, **not** the `task` tool call ID. To
  link a subagent's output to the call that spawned it, read `lc_subagent_tool_call_id` from its
  `messages` metadata (`deepagents>=0.7.33`).
- Nested subagents add more segments; test with `any(s.startswith("tools:") for s in ns)`.
- `updates` chunks are keyed by graph node: always `model` and `tools`, plus
  `{MiddlewareName}.{hook}` nodes for middleware with `before_agent` / `before_model` /
  `after_model` / `after_agent` hooks (e.g. `PatchToolCallsMiddleware.before_agent`). List them
  for your configuration with `list(agent.get_graph().nodes)`.
- A finished sync subagent appears in the coordinator's (`ns == ()`) `tools` update as a
  `ToolMessage` named `task`.

## Patterns

Progress per agent:

```python
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Summarise AI safety research"}]},
    stream_mode="updates", subgraphs=True, version="v2",
):
    if chunk["type"] != "updates":
        continue
    who = chunk["ns"][0] if chunk["ns"] else "main"
    for node, delta in chunk["data"].items():
        print(f"[{who}] {node}")
```

Tokens labelled by agent (give the coordinator a `name=` on `create_deep_agent`, or its tokens
carry no name):

```python
from langchain.messages import AIMessage

for chunk in agent.stream(inputs, stream_mode="messages", subgraphs=True, version="v2"):
    token, metadata = chunk["data"]
    if isinstance(token, AIMessage) and token.text:
        print(f"[{metadata.get('lc_agent_name')}] {token.text}", end="", flush=True)
```

- **Tool calls:** in `messages`, an `AIMessageChunk` with `tool_call_chunks` carries the tool name
  first and the arguments in pieces; a `ToolMessage` is the result. Skip chunks with
  `tool_call_chunks` when printing prose.
- **Custom events:** inside a tool, `writer = get_stream_writer()` (from `langgraph.config`) then
  `writer({"status": "analyzing", "progress": 50})`; consume with `stream_mode="custom"`.

### Chunk shapes

| Call | Chunk |
|---|---|
| `version="v2"` (any modes) | dict with `type` (the mode), `ns`, `data` |
| one mode, `subgraphs=True` | `(namespace, data)` |
| several modes, `subgraphs=True` | `(namespace, mode, data)` |
| one mode, no subgraphs | `data` |
| several modes, no subgraphs | `(mode, data)` |

`version="v2"` needs LangGraph 1.1 or later. TypeScript: `agent.stream(input, { streamMode, subgraphs: true })`
yields `[namespace, chunk]` tuples.

### Interrupts in a stream

```python
from langgraph.types import Command

stream_input = {"messages": [{"role": "user", "content": "Delete temp.txt"}]}
while True:
    pending = None
    for chunk in agent.stream(stream_input, stream_mode=["messages", "updates"],
                              version="v2", config=config):
        if chunk["type"] == "updates" and isinstance(chunk["data"], dict) \
                and "__interrupt__" in chunk["data"]:
            pending = chunk["data"]["__interrupt__"][0]
    if pending is None:
        break
    decisions = [{"type": "approve"} for _ in pending.value["action_requests"]]
    stream_input = Command(resume={"decisions": decisions})   # same config / thread_id
```

Decision types and the checkpointer requirement: [human-in-the-loop.md](human-in-the-loop.md).

### Async subagent runs

Runs started by the async subagent tools on the same deployment, and the notification runs that
wake the supervisor, stream like your own runs (`deepagents>=0.7.39`): modes `values`, `updates`,
`messages-tuple`, `custom`, with `stream_subgraphs` and `stream_resumable` on, so a client can join
late and replay. Remote (`url`) subagents keep their server's defaults.

## Event streaming (deprecated)

Kept for migration only; a future release removes it. It adds a per-delegation projection:

```python
stream = agent.stream_events(inputs, version="v3")
for sub in stream.subagents:              # one handle per task call
    print(sub.name, sub.path, sub.status)
    for message in sub.messages:
        print(message.text)
```

- Handle fields (Python): `name` (the `subagent_type` used), `path`, `status` (`started`,
  `completed`, `failed`, `interrupted`), `messages`, `tool_calls`, `values`, `subagents` (nested),
  `output`. Projections open lazily, only when accessed.
- Concurrent: `astream_events` plus `asyncio.gather`, or sync `stream.interleave("messages", "subagents")`.
- `stream.subagents` is the user-facing view; `stream.subgraphs` shows raw graph structure.
- TypeScript: `toolCalls`, plus `taskInput` (a promise for the task prompt).

## Frontend (`useStream`)

The pages use `@langchain/react` 2.0 (Vue, Svelte, Angular: the 0.4.x `lts` line). Point
`useStream` at an Agent Server (`langgraph dev` serves `http://localhost:2024`) with `apiUrl` and
`assistantId` (the graph name in `langgraph.json`). The backend agent itself is plain
`create_deep_agent`.

| Projection | Holds |
|---|---|
| `stream.messages` | Coordinator messages only |
| `stream.subagents` | Map of `SubagentDiscoverySnapshot`s: identity, namespace, status, `output` |
| `stream.values` | Agent state: `todos`, plans, any custom key |
| `useMessages(stream, subagent)`, `useToolCalls(stream, subagent)` | One subagent's messages / tool calls |

### Subagent cards

- No extra options: render `stream.messages`, and attach a card under each AI message for every
  tool call whose `id` matches a snapshot (`new Map(subagents.map(s => [s.id, s]))`).
- **A snapshot has no messages.** Mount `useMessages` / `useToolCalls` inside the card; they
  subscribe only while mounted (on Agent Server 0.19+ open cards share one filtered connection).
- **`status`:** `"running"`, `"complete"`, `"error"`, `"incomplete"` (no result and nothing
  streaming, e.g. waiting on an interrupt; back to `"running"` on resume). `output` holds the
  final text once complete.
- Submit through the root stream. The default recursion limit is 10,000; pass
  `{ config: { recursion_limit: ... } }` to `stream.submit` only for unusually deep graphs.
- Show errors per card; collapse finished cards when there are many.

### Todo list

- **Opt-in:** add `TodoListMiddleware()` (from `langchain.agents.middleware`) to
  `create_deep_agent(middleware=[...])`. It adds `write_todos` and the `todos` state key; without
  it `stream.values.todos` doesn't exist.
- Each todo has `content` and `status`: `"pending"` → `"in_progress"` → `"completed"`.
- Read `stream.values?.todos ?? []`; it updates reactively, so no polling. Hide the panel while
  empty, or show "creating a plan" while `stream.isLoading`.

### Sandbox IDE (file tree, code/diff viewer, chat)

1. **Agent:** `create_deep_agent(backend=...)` with a sandbox backend (e.g. `LangSmithSandbox`
   from `deepagents.backends.langsmith`) gets filesystem tools and `execute` automatically. Build
   it in a graph factory that reads `thread_id` from `get_config()["configurable"]`.
2. **File API:** a FastAPI app registered under `http.app` in `langgraph.json`, with routes such
   as `/sandbox/{thread_id}/tree` and `/sandbox/{thread_id}/file`, served on the same host as the
   agent.
3. **One resolver:** both call the same `get_or_create_sandbox_for_thread(thread_id)`, which keeps
   the sandbox ID in **thread metadata** (`sandbox_id`). Nothing else decides which sandbox a
   thread uses, so no in-memory cache is needed.
4. **Frontend:** create the thread on load (`stream.client.threads.create()`), keep its ID in
   `sessionStorage` and pass `threadId` / `onThreadId` to `useStream` so reloads reconnect to the
   same sandbox. "New thread" clears the stored ID.
5. **Live sync:** when a `ToolMessage` for `write_file` or `edit_file` arrives, refetch that file;
   after `execute`, refetch everything (a shell command can touch any file). The Python best
   practices also list `delete` among the tools to watch. Snapshot files before each run and default
   changed files to the diff view.

- **Gotcha:** `http.app` routes take priority over built-in routes; don't shadow `/threads` or
  `/runs`.
- Thread-scoped sandboxes for production; keep secrets out of the sandbox (use the sandbox auth
  proxy); filter `node_modules` from the tree; add rate limits and error handling
  ([human-in-the-loop.md](human-in-the-loop.md)) before letting a coding agent run unattended.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
