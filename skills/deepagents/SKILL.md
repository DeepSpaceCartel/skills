---
name: deepagents
description: Building agents with LangChain's Deep Agents SDK (Python `deepagents`, TypeScript `deepagents`; docs at https://docs.langchain.com/oss/python/deepagents/overview) - project-agnostic. Covers create_deep_agent and its middleware stack, models and harness profiles, custom and MCP tools, filesystem backends (State, Store, Filesystem, LocalShell, Composite, sandboxes), permissions, subagents (sync, fork, async, dynamic), human-in-the-loop interrupts and resume, context management (offloading, summarization), long-term memory, skills inside agents, streaming and frontends, checkpointers and stores for production, rubrics, ACP/AG-UI, and the Deep Agents Code CLI (dcode). Use when designing, writing, reviewing or debugging a deep agent or its tools, subagents, memory or deployment, or when choosing between Deep Agents, LangGraph, LangChain create_agent and the Claude Agent SDK. Not for plain LangGraph workflows without the harness, or for writing Agent Skills themselves (see skill).
---

# Deep Agents

Deep Agents is LangChain's **agent harness**: the ordinary tool-calling loop of
`create_agent` plus a fixed middleware stack that gives the model a filesystem for
context, subagents to delegate to, automatic summarization, optional planning, memory
and skills. It runs on LangGraph, so checkpoints, interrupts, streaming and the Agent
Server all apply. The SDK is MIT-licensed; LangSmith Managed Agents hosts the same
harness.

The skill is about **the decisions you have to get right**. The API detail lives in
`references/`.

## When to use it, and when not

| You need | Use |
|---|---|
| Open-ended, multi-step work: research, coding, analysis over many documents, long runs | `create_deep_agent` |
| One model call with tools, short loops, a fixed flow | LangChain `create_agent` (same building blocks, no harness) |
| A deterministic pipeline with LLM steps, branches you choose | a LangGraph graph; a deep agent can be one node |
| A Claude-only agent that runs inside its own sandbox | the Claude Agent SDK (compare in [`references/customization.md`](references/customization.md)) |

Start with the simplest tier that works. A batch job that classifies 10,000 documents is
a loop over single model calls, not a deep agent.

## The minimum

```python
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

def search_jobs(query: str, limit: int = 20) -> list[dict]:
    """Search open jobs by title or skill. Returns id, title, company, location."""
    ...

agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",        # "provider:model" or a chat model instance
    tools=[search_jobs],
    system_prompt="You shortlist jobs for one candidate. ...",
    checkpointer=InMemorySaver(),             # needed for interrupts and multi-turn threads
)

config = {"configurable": {"thread_id": "cv-42"}}
result = agent.invoke({"messages": [{"role": "user", "content": "Find staff platform roles"}]}, config)
print(result["messages"][-1].content)
```

You get without asking: file tools `ls`, `read_file`, `write_file`, `edit_file`,
`delete`, `glob`, `grep` on an in-thread `StateBackend`; a `task` tool with a
general-purpose subagent; summarization; prompt caching on Anthropic and Bedrock.
`execute` only appears with a sandbox or shell backend. **Planning (`write_todos`) is
opt-in since 0.7**: add `TodoListMiddleware()` to `middleware=`.

## Rules

1. **Design the filesystem first.** Every deep agent is a model plus a filesystem. Decide
   which paths are scratch (one thread, `StateBackend`), which outlive the thread
   (`StoreBackend` routed under e.g. `/memories/`), and which touch real files. Route with
   `CompositeBackend(default=StateBackend(), routes={...})`.
2. **Never give the host to an agent.** `FilesystemBackend` with the default
   `virtual_mode=False` lets paths escape `root_dir`; `LocalShellBackend` is an
   unsandboxed shell. Anything that runs code goes in a sandbox, and secrets never go
   into the sandbox.
3. **Permissions cover only the built-in file tools.** Sandboxes' `execute`, your tools,
   MCP tools and the interpreter's `fs`/PTC bypass `permissions=`. Gate those with
   `interrupt_on` or inside the tool.
4. **Delegate to isolate context, not to look organised.** A subagent earns its place
   when its work would flood the main context (many searches, big documents) or needs
   different tools or a different model. Its final message is all the parent sees: make
   its prompt demand a compact, self-contained answer, or give it a `response_format`.
5. **Return small tool results.** Results over ~20k tokens are offloaded to
   `/large_tool_results/` with a preview, which costs another round trip to read. Have
   tools return ids and summaries; let the agent fetch detail on demand.
6. **Interrupts need a checkpointer and the same `thread_id` on resume.** Resume with
   `Command(resume={"decisions": [...]})`, one decision per pending action, in order. Deny
   with `reject`, never `respond` (the model reads `respond` as success).
7. **Bound every run.** The recursion limit defaults to 10,000 steps. Add
   `ModelCallLimitMiddleware` / `ToolCallLimitMiddleware`, keep a cost budget per run,
   and trace with LangSmith (or another OpenTelemetry backend) from the first day.
8. **Overrides replace, they don't merge.** A middleware you pass whose `.name` matches a
   built-in (e.g. `SummarizationMiddleware`, `FilesystemMiddleware`) replaces it whole:
   pass the backend, permissions and thresholds again. Declarative subagents don't
   inherit your overrides; the general-purpose subagent does.
9. **No per-run state on middleware instances.** Subagents, parallel tool calls and
   threads share them; return state updates instead.
10. **Pin and re-check versions.** The SDK moves fast (0.7.x in December 2026): planning
    went opt-in in 0.7, `delete` and name-matched overrides arrived in 0.7, fork-mode
    subagents in 0.7.13. Check the changelog before trusting an older example.

## Memory, skills and context

- **Short-term**: the thread's messages and files, kept by the checkpointer.
  **Long-term**: files on a `StoreBackend`, scoped by a `namespace` function (per user,
  per assistant, shared), plus `memory=["/memories/AGENTS.md"]` files that are always in
  the prompt and that the agent may edit. Decide who may write each scope: a shared memory
  that any user's agent can edit is a prompt-injection channel.
- **Skills** (`skills=["/skills/"]`) are Agent Skills folders read with progressive
  disclosure: front matter at start, body when needed. Custom subagents need their own
  `skills` list.
- **Summarization** fires at ~85% of the model's input limit and keeps the most recent
  ~10%; the full history is written to `/conversation_history/`. Summaries are text only,
  so media in old turns is lost.

Details: [`references/context-and-memory.md`](references/context-and-memory.md),
[`references/skills-in-agents.md`](references/skills-in-agents.md).

## Production shape

- `checkpointer=` and `store=`: in-memory for tests, `PostgresSaver` / `PostgresStore`
  (call `.setup()` once) when self-hosting, nothing when the Agent Server or Managed
  Agents provides them.
- One `thread_id` per conversation or job. Per-user values (user id, API keys, flags) go
  in runtime context (`context_schema`), not in the prompt.
- Serve with `langgraph dev` locally and the Agent Server (`langgraph build` image or
  LangSmith) in production. It gives threads, runs, streaming, webhooks and auth.
- Evaluate on a fixed set of tasks with known answers before tuning prompts.
  `RubricMiddleware` (Python, 0.6.5+) grades and retries inside a run.

Details: [`references/production.md`](references/production.md).

## Worked example: a review step that waits for a person

Before (the agent sends whatever it drafts):

```python
agent = create_deep_agent(model=model, tools=[draft_cv, send_application])
```

After (sending pauses for approval; the draft can be edited; the run resumes on the same
thread):

```python
from langgraph.types import Command

agent = create_deep_agent(
    model=model,
    tools=[draft_cv, send_application],
    interrupt_on={"send_application": {"allowed_decisions": ["approve", "edit", "reject"]}},
    checkpointer=checkpointer,
)
out = agent.invoke({"messages": [...]}, config)
if "__interrupt__" in out:
    # show out["__interrupt__"][0].value["action_requests"] to the person, then:
    agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config)
```

## Related

- [`skill`](../skill/SKILL.md): writing the Agent Skills a deep agent loads.
- [`system-design`](../system-design/SKILL.md): sizing model calls, tokens and cost per run.
- [`production-operations`](../production-operations/SKILL.md): monitoring and incidents for an agent service.
- [`owasp-asvs`](../owasp-asvs/SKILL.md), [`secure-reliable-systems`](../secure-reliable-systems/SKILL.md): credentials, sandboxes, least privilege.
- [`kubernetes`](../kubernetes/SKILL.md): running agent workers and sandboxes on a cluster.

## Where to look

| File | Covers |
|---|---|
| [`references/customization.md`](references/customization.md) | `create_deep_agent` signature, models and the OpenAI Responses default, tools and MCP, prompt layering, the middleware stack and overrides, harness and provider profiles, structured output, multimodal, comparison with the Claude Agent SDK |
| [`references/backends-and-sandboxes.md`](references/backends-and-sandboxes.md) | State, Store, ContextHub, Filesystem, LocalShell and Composite backends, custom backends, sandbox providers and lifecycles, file transfer, QuickJS interpreters and PTC, browser use |
| [`references/permissions-and-protocols.md`](references/permissions-and-protocols.md) | `FilesystemPermission` rules, interrupt mode, subagent permissions, what permissions don't cover; ACP, AG-UI, A2A |
| [`references/subagents.md`](references/subagents.md) | `task`, the general-purpose subagent, dict and compiled subagents, fork mode, async and dynamic subagents, what comes back |
| [`references/human-in-the-loop.md`](references/human-in-the-loop.md) | `interrupt_on`, decisions and resume, interrupts in subagents and tools, retries, fallbacks and call limits |
| [`references/context-and-memory.md`](references/context-and-memory.md) | What fills the window, offloading, summarization settings, runtime context, long-term memory scopes, RAG patterns |
| [`references/skills-in-agents.md`](references/skills-in-agents.md) | Loading skills, sources and precedence, skills per subagent, skill-scoped tools, pinning and reloading |
| [`references/streaming-and-frontend.md`](references/streaming-and-frontend.md) | Stream modes, subagent namespaces, event streaming, `useStream`, todo lists and sandbox UIs |
| [`references/production.md`](references/production.md) | Deployment, checkpointer and store choices, multi-tenancy and auth, limits, tracing, rubrics, benchmarks, recipes |
| [`references/cli.md`](references/cli.md) | Deep Agents Code (`dcode`): install, approval modes, config, providers, MCP, hooks, plugins, sandboxes, commands |

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
