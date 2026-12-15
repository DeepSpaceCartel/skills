# Human-in-the-loop and fault tolerance

Pausing a deep agent for a person's decision before a tool runs (`interrupt_on`, the decisions a
reviewer may return, resuming with `Command`, interrupts inside subagents and on protected
filesystem paths), and the middleware that keeps a run alive through transient errors, outages,
refusals and runaway loops. Both lean on the checkpointer and the thread ID. Sources:
https://docs.langchain.com/oss/python/deepagents/human-in-the-loop,
https://docs.langchain.com/oss/python/deepagents/fault-tolerance.

## Rules first

- **A checkpointer is mandatory** for any interrupt. Without one, state is not kept between the
  pause and the resume.
- **Resume on the same thread:** pass the identical `config={"configurable": {"thread_id": ...}}`.
- **One decision per pending action, in the order of `action_requests`.**
- **Deny with `reject`, never with `respond`.** `respond` is for when the human *is* the tool
  (answering an `ask_user` prompt); the model may read a `respond` message as a successful result.
- **Edit sparingly.** Large argument changes can make the model rethink, retry or do something
  unexpected.

## Configure `interrupt_on`

`interrupt_on` maps a tool name to one of:

| Value | Effect |
|---|---|
| `True` | Pause on every call; allowed decisions `approve`, `edit`, `reject`, `respond` |
| `False` | Never pause |
| `{"allowed_decisions": [...]}` (an `InterruptOnConfig`) | Pause, offering only the listed decisions |
| `{"allowed_decisions": [...], "when": predicate}` | Pause only when `predicate(request)` is `True` (`langchain>=1.3.3`) |

Setting it adds `HumanInTheLoopMiddleware` to the stack. TypeScript: `interruptOn` on
`createDeepAgent`; the `when` predicate is Python-only.

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import ToolCallRequest
from langgraph.checkpoint.memory import MemorySaver

def outside_workspace(request: ToolCallRequest) -> bool:
    return not request.tool_call["args"].get("file_path", "").startswith("/workspace/")

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[delete_record, send_email, lookup],
    interrupt_on={
        "delete_record": True,                                          # all decisions
        "send_email": {"allowed_decisions": ["approve", "edit", "reject"]},
        "write_file": {"allowed_decisions": ["approve", "reject"],
                       "when": outside_workspace},                      # only some calls
        "lookup": False,
    },
    checkpointer=MemorySaver(),        # required
)
```

Built-in tools (`write_file`, `edit_file`, `ls`, `read_file`) are keyed by name the same way.
Calls the `when` predicate lets through are never put in front of the reviewer.

### Choose decisions by risk

| Risk | `allowed_decisions` |
|---|---|
| Destructive or outward-facing (delete, send) | `["approve", "edit", "reject"]` |
| Moderate (writes) | `["approve", "reject"]` |
| Must be seen, may not be refused | `["approve"]` |
| Read-only | `False` (no interrupt) |

## Decisions and their payloads

| `type` | Payload | Result |
|---|---|---|
| `approve` | `{"type": "approve"}` | The tool runs with the proposed arguments |
| `edit` | `{"type": "edit", "edited_action": {"name": <tool>, "args": {...}}}` | The tool runs with the new arguments; `name` is required |
| `reject` | `{"type": "reject", "message": "..."}` | The tool is skipped and the message goes back to the model |
| `respond` | `{"type": "respond", "message": "..."}` (`message` required) | The tool is skipped; the message reaches the model as a **successful** tool result ([LangChain HITL](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)) |

- **`reject` without a `message`** sends a default note: not executed, don't retry unless the user
  asks. For side-effecting tools write your own and say what to do next (give up, ask, try a
  safer path).

## Handle and resume

The paused result carries `__interrupt__`; its first item's `.value` holds `action_requests`
(each with `name`, `args`) and `review_configs` (each with `action_name`, `allowed_decisions`).

```python
from langchain_core.utils.uuid import uuid7
from langgraph.types import Command

config = {"configurable": {"thread_id": str(uuid7())}}
result = agent.invoke({"messages": [{"role": "user", "content": "Delete record 42"}]}, config=config)

while result.get("__interrupt__"):
    pending = result["__interrupt__"][0].value
    allowed = {c["action_name"]: c["allowed_decisions"] for c in pending["review_configs"]}
    decisions = [ask_reviewer(a["name"], a["args"], allowed[a["name"]])   # your UI
                 for a in pending["action_requests"]]                      # same order
    result = agent.invoke(Command(resume={"decisions": decisions}), config=config)

print(result["messages"][-1].content)
```

- **Several tool calls needing approval in one turn arrive as one interrupt** with several
  `action_requests`; answer them all in one `decisions` list.
- **Flat versus keyed resume:** a normal `interrupt_on` pause resumes with the flat
  `{"decisions": [...]}`. When several separate interrupts are pending at once (parallel
  branches), the resume value becomes a dict keyed by interrupt ID (see LangGraph's interrupts
  page).
- If a run stops before a tool returns, `PatchToolCallsMiddleware` repairs the dangling tool call
  in history on the next run; you don't patch messages yourself.

### While streaming

Stream with `stream_mode=["messages", "updates"]` and `version="v2"`: `messages` gives tokens,
`updates` carries `__interrupt__`. When the stream ends with an interrupt pending, collect the
decisions and stream again with `Command(resume={"decisions": decisions})` as the input, same
config. Full loop in [streaming-and-frontend.md](streaming-and-frontend.md).

## Interrupts in subagents

| Kind | How | Resume with |
|---|---|---|
| On a subagent's tool calls | `interrupt_on` key in the subagent spec; inherits the parent's map, its own value wins | `Command(resume={"decisions": [...]})` on the parent's thread |
| Inside a tool | The tool calls LangGraph's `interrupt(payload)` and uses the value it returns | `Command(resume=<whatever the tool expects>)`, e.g. `{"approved": True}` |
| Async subagent waiting | It reports `waiting`; the supervisor can't approve for the user | `client.runs.create(task_id, graph_id, command={"resume": {interrupt_id: answer}})` on the **subagent's** thread |

```python
agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[delete_file, read_file],
    interrupt_on={"delete_file": True, "read_file": False},
    subagents=[{
        "name": "file-manager",
        "description": "Manages file operations",
        "system_prompt": "You manage files.",
        "tools": [delete_file, read_file],
        "interrupt_on": {"delete_file": True, "read_file": True},   # stricter here
    }],
    checkpointer=checkpointer,
)
```

```python
from langchain.tools import tool
from langgraph.types import interrupt

@tool
def request_approval(action_description: str) -> str:
    """Ask a person to approve an action."""
    answer = interrupt({"type": "approval_request", "action": action_description})
    return "APPROVED" if answer.get("approved") else f"REJECTED: {answer.get('reason', '')}"
```

- A sync subagent's interrupt shows up on the **parent's** result and in the parent's `updates`
  stream; `subgraphs=True` is not needed for that, only for the subagent's tokens.
- **Gotcha:** subagents dispatched by interpreter code (dynamic subagents) skip the parent's
  `interrupt_on`; gate the `eval` tool. See [subagents.md](subagents.md).

## Filesystem permission interrupts

`FilesystemPermission(..., mode="interrupt")` pauses built-in `write_file` / `edit_file` on
matching paths with the same interrupt shape (action name = the filesystem tool's name).
Needs `deepagents>=0.6.8` and a checkpointer; merges with `interrupt_on`.

```python
from deepagents import FilesystemPermission, create_deep_agent

agent = create_deep_agent(
    model=model,
    permissions=[FilesystemPermission(operations=["write"], paths=["/secrets/**"], mode="interrupt")],
    checkpointer=MemorySaver(),
)
```

## Fault tolerance: pick by who fixes the error

| Error | Who fixes it | Use |
|---|---|---|
| Network blip, rate limit, timeout | The system | `ModelRetryMiddleware`, `ToolRetryMiddleware` (exponential backoff) |
| Tool raised on bad input, parse failure | The model | `ToolErrorMiddleware` turns it into an error `ToolMessage` |
| Provider down | The system | `ModelFallbackMiddleware` |
| Model refused | The system, then you | `ModelFallbackMiddleware`, then catch `ModelRefusalError` |
| Missing information, unclear request | A person | `interrupt_on` / `interrupt()` (above) |
| Runaway loop, budget burn | The system | `ModelCallLimitMiddleware`, `ToolCallLimitMiddleware` |
| Anything unexpected | You | Nothing: let it raise |

All are passed in `middleware=[...]` on `create_deep_agent`, imported from
`langchain.agents.middleware`. The pages show them one or two at a time; the combined list below
is for illustration, and they say nothing about the relative order of these entries.

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import (
    ModelCallLimitMiddleware, ModelFallbackMiddleware, ModelRetryMiddleware,
    ToolCallLimitMiddleware, ToolErrorMiddleware, ToolRetryMiddleware,
)

def on_error(exc, request):
    if isinstance(exc, ValueError):
        return f"`{request.tool_call['name']}` failed: {type(exc).__name__}. Fix the input."
    # returning None lets everything else propagate

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        ModelRetryMiddleware(max_retries=3, backoff_factor=2.0, initial_delay=1.0),
        ToolRetryMiddleware(max_retries=2, tools=["search", "fetch_url"],
                            retry_on=(TimeoutError, ConnectionError)),
        ToolErrorMiddleware(on_error),                 # langchain>=1.3.14
        ModelFallbackMiddleware("gpt-6.1-sol"),
        ModelCallLimitMiddleware(run_limit=50),
        ToolCallLimitMiddleware(run_limit=200),
    ],
)
```

- **Scope tool retries** with `tools=[...]` to calls that can succeed on a second try (remote
  APIs), not to `read_file`.
- **Retryable by default:** provider packages raise typed errors (`ModelRateLimitError`,
  `ModelTimeoutError`, `ModelAuthenticationError`, …) with an `is_retryable` flag the retry
  middleware respects.
- **Without `ToolErrorMiddleware`, a tool exception halts the run.** Return text only for the
  errors the model can act on; unknown ones should propagate.
- **Call limits:** `run_limit` resets on every invocation; `thread_limit` counts across the whole
  conversation and **needs a checkpointer**.
- **Request rate:** throttle at the model, not in middleware:
  `init_chat_model(..., rate_limiter=InMemoryRateLimiter(requests_per_second=..., check_every_n_seconds=..., max_bucket_size=...))`.
- **Refusals (`>=0.7.33`):** a refusal raises `ModelRefusalError` instead of looking like
  success. `ModelRefusalMiddleware` sits after your middleware, so your `ModelFallbackMiddleware`
  tries the next model first. Model-level `with_fallbacks` does **not** catch refusals. If every
  model refuses, catch `ModelRefusalError` around `invoke`; the refused reply isn't saved, so the
  thread can carry on.

### Checkpoints and recovery

The two pages above tie fault handling to checkpoints only in these places: interrupts and
`thread_limit` need a checkpointer, and `PatchToolCallsMiddleware` repairs history when a run
resumes after an interruption. Replaying from a checkpoint after a crash, and durable execution
in general, are LangGraph features not described on these pages; see the LangGraph persistence
and durable-execution docs before relying on them.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
