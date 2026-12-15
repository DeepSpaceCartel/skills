# Customizing the harness: models, tools, prompts, middleware, profiles

What `create_deep_agent` accepts and what it builds from it: model choice, custom and MCP
tools, the system prompt and how it is layered, the fixed middleware stack and how to
replace one of its pieces, harness and provider profiles, structured output and multimodal
input. Backends, subagents, memory, skills and human-in-the-loop each have their own
reference file.

Sources: https://docs.langchain.com/oss/python/deepagents/customization,
https://docs.langchain.com/oss/python/deepagents/models,
https://docs.langchain.com/oss/python/deepagents/profiles,
https://docs.langchain.com/oss/python/deepagents/tools,
https://docs.langchain.com/oss/python/deepagents/multimodal,
https://docs.langchain.com/oss/python/deepagents/comparison

## The signature

```python
create_deep_agent(
    model: str | BaseChatModel | None = None,
    tools: Sequence[BaseTool | Callable | dict[str, Any]] | None = None,
    *,
    system_prompt: str | SystemMessage | None = None,
    middleware: Sequence[AgentMiddleware] = (),
    subagents: Sequence[SubAgent | CompiledSubAgent | AsyncSubAgent] | None = None,
    skills: list[str] | None = None,
    memory: list[str] | None = None,
    permissions: list[FilesystemPermission] | None = None,
    backend: BackendProtocol | None = None,          # StateBackend when omitted
    interrupt_on: dict[str, bool | InterruptOnConfig] | None = None,
    response_format: ... | None = None,
    state_schema: type[DeepAgentState] | None = None,
    context_schema: type[ContextT] | None = None,    # per-run context: user id, keys, flags
    checkpointer: Checkpointer | None = None,
    store: BaseStore | None = None,
    debug: bool = False,
    name: str | None = None,
    cache: BaseCache | None = None,
) -> CompiledStateGraph
```

The result is a compiled LangGraph graph: `invoke`, `ainvoke`, `stream`, `astream`, a
`thread_id` in `config={"configurable": {...}}`, checkpoints and interrupts all work as in
LangGraph. TypeScript: `createDeepAgent({ model, tools, systemPrompt, interruptOn, ... })`,
camelCase throughout.

To build an agent without the harness, use LangChain's `create_agent` or a LangGraph graph
of your own; `create_deep_agent` is `create_agent` plus a pre-assembled middleware stack.

## Model

- A string `"provider:model"` is resolved through `init_chat_model`. Only the **first**
  colon splits provider from model, so `ollama:some-model:tag` keeps `:tag` in the id.
- Pass an instance (`init_chat_model(...)` or `ChatAnthropic(...)`) for full control of
  kwargs. The model **must support tool calling**.
- Chat models retry transient API errors with backoff; tune `max_retries` and `timeout` on
  the model, not in the harness.
- `openai:` strings get a built-in provider profile that turns on the **Responses API**.
  For Chat Completions, build the model with `use_responses_api=False`. For no data
  retention with reasoning kept: `store=False, include=["reasoning.encrypted_content"]`.
- The harness appends its prompt sections as **structured content blocks**. Some
  OpenAI-compatible proxies accept only a plain string for `system`, and either reject the
  request or silently drop the prompt. Fix: subclass `ChatOpenAI`, override
  `_get_request_payload` to join the text blocks into a string.
- Per-request model choice: put the choice in runtime context (`context_schema`) and swap
  the model in a `@wrap_model_call` middleware.

## Tools

- `tools=[...]` takes plain functions (docstring = description, type hints = schema),
  LangChain `@tool` objects, or tool dicts. They sit beside the built-in tools: `ls`,
  `read_file`, `write_file`, `edit_file`, `delete` (0.7+), `glob`, `grep`, `execute` (only
  with a sandbox backend), `task` (subagents). **Planning is opt-in since 0.7**: pass
  `TodoListMiddleware()` (from `langchain.agents.middleware`) in `middleware=` to get
  `write_todos`. Older tutorials and posts assume it is always there.
- Tool names and descriptions are prompt text: the model picks tools from them. Keep them
  specific, and return compact results; large outputs are offloaded to files by the harness
  but still cost a round trip.
- **MCP:** `pip install "langchain[mcp]"`, then

  ```python
  from langchain.mcp import MCPAdapter

  async with MCPAdapter({"mcpServers": {"jobs": {"url": "http://localhost:8000/mcp"}}}) as adapter:
      tools = await adapter.list_tools()
      agent = create_deep_agent(model="anthropic:claude-sonnet-5", tools=tools)
      await agent.ainvoke({"messages": [...]}, config={"configurable": {"thread_id": "1"}})
  ```

  The agent must run inside the adapter's context. TypeScript: `@langchain/mcp-adapters`.
- **Hide built-in file tools:** register a harness profile with
  `excluded_tools=frozenset({"ls", "read_file", ...})`. Removing `FilesystemMiddleware`
  itself is refused.
- **Allow only some file tools** (0.7+): pass your own
  `FilesystemMiddleware(backend=backend, tools=["read_file", "ls", "glob", "grep"])` in
  `middleware=`. `read_file` is mandatory (omitting it raises `ValueError`); `execute` and
  `delete` vanish anyway when the backend can't do them. Your own `tools=` are unaffected.

## System prompt and how it is layered

`system_prompt=` takes a string, or for the main agent a `SystemMessage` with content
blocks (subagent dict specs take strings only). The final prompt is assembled as:

1. your `system_prompt` (always first),
2. the profile's `base_system_prompt` if one is set,
3. the harness's own sections (filesystem, subagents, todos if enabled, skills, memory),
4. the profile's `system_prompt_suffix` (always last).

For declarative subagents, a profile `base_system_prompt` **replaces** the authored prompt;
a suffix appends. The auto-added general-purpose subagent takes
`general_purpose_subagent.system_prompt`, else the profile's `base_system_prompt`, else the
SDK default, then the suffix.

Write the prompt about the job, not about the tools: the harness already explains its own
tools. Say what good output looks like, when to plan, when to delegate, and when to stop.

## The middleware stack

`create_deep_agent` assembles middleware in a fixed order. With only a model you get the
**bare stack**: filesystem, subagents (for the general-purpose subagent), summarization,
patch-tool-calls, prompt caching, profile extras, unsupported-content, model-refusal,
excluded-tool filtering. The **full stack**, first to last:

| # | Middleware | Present when |
|---|---|---|
| 1 | `FilesystemMiddleware` (+ permission enforcement) | always; permissions when `permissions=` |
| 2 | `SubAgentMiddleware` (the `task` tool) | any synchronous subagent, incl. general-purpose |
| 3 | `SummarizationMiddleware` | always |
| 4 | `PatchToolCallsMiddleware` (repairs dangling tool calls after resume) | always |
| 5 | `AsyncSubAgentMiddleware` | async subagents configured |
| 6 | **your `middleware=`** | when passed |
| 7 | profile `extra_middleware` | profile defines it |
| 8 | `SkillsMiddleware` | `skills=` passed |
| 9 | `AnthropicPromptCachingMiddleware`, `BedrockPromptCachingMiddleware` | always; no-op on other models |
| 10 | `MemoryMiddleware` | `memory=` passed |
| 11 | `HumanInTheLoopMiddleware` | `interrupt_on=` passed |
| 12 | `UnsupportedContentMiddleware` | always |
| 13 | `ModelRefusalMiddleware` (raises `ModelRefusalError`) | always |
| 14 | excluded-tool filtering | profile lists `excluded_tools` |

Rules that follow from the order:

- Memory sits after prompt caching so memory edits don't break the cached prefix.
- Skills see the summarized conversation and the model actually called.
- A `ModelFallbackMiddleware` you pass sits before refusal handling, so a refusal tries the
  next model first.
- Subagent graphs get the same shape **minus** `SubAgentMiddleware`: only the parent has
  `task`.

**Replacing a built-in** (0.7+): pass an instance whose `.name` matches, e.g. a configured
`SummarizationMiddleware(model=..., backend=..., summary_prompt=...)` or one with custom
`trigger`/`keep`. It replaces the default in place and is **not merged** with it: give it
every setting it needs. A replacement `FilesystemMiddleware` does not inherit `backend=` or
`permissions=` from `create_deep_agent`; pass them again. Instances with new names land at
slot 6.

**Inheritance:** the general-purpose subagent inherits your overrides of default
middleware. Declarative subagents do **not**: put overrides in that subagent's own
`middleware` field.

**Custom middleware:** decorators such as `@wrap_tool_call` and `@wrap_model_call`, or a
subclass of `AgentMiddleware` with hooks like `before_agent`. **Never keep per-run state
on `self`.** Subagents, parallel tool calls and concurrent threads share the instance;
return state updates instead (`return {"x": state.get("x", 0) + 1}`), which are
thread-scoped.

Other prebuilt pieces: LangChain's prebuilt middleware (retries, fallbacks, PII),
`create_summarization_tool_middleware` (lets the agent compact at a moment it chooses, e.g.
between tasks), and `CodeInterpreterMiddleware` from `langchain_quickjs` (an `eval` tool for
JavaScript; see backends-and-sandboxes.md).

Tracing: built-in middleware omits lifecycle-hook inputs from LangSmith spans (0.7.9+);
model and tool calls are still traced.

## Profiles (beta)

Behaviour that should follow the **model** rather than the call site goes in a profile.

**Harness profile** (`HarnessProfile`, registered with `register_harness_profile(key, profile)`):

| Field | Effect |
|---|---|
| `base_system_prompt` | base instructions after the caller's; replaces declarative subagents' prompts |
| `system_prompt_suffix` | appended last, to main agent and all subagents |
| `tool_description_overrides` | rewrite a tool's description by name |
| `excluded_tools` | drop tools by name (built-in or yours) |
| `excluded_middleware` | drop middleware by class, name string, or `"module:Class"` ref |
| `extra_middleware` | append middleware (instances or a factory) |
| `general_purpose_subagent` | `GeneralPurposeSubagentProfile(enabled=False, ...)`: disable, rename, re-prompt |

```python
from deepagents import HarnessProfile, register_harness_profile

register_harness_profile(
    "anthropic:claude-sonnet-5",
    HarnessProfile(system_prompt_suffix="Answer in under 150 words."),
)
```

- Keys: `provider` (all its models) or `provider:model`. No wildcard: to apply something
  everywhere, register it under each provider you use.
- Re-registering merges: prompts and the subagent profile take the new value when set,
  overrides merge per key, exclusions union, `extra_middleware` replaces by concrete type.
- Excluding `FilesystemMiddleware`, `SubAgentMiddleware` or the permission middleware
  raises `ValueError`. To remove `task`, disable the general-purpose subagent and pass no
  synchronous subagents.
- Model instances look up profiles by their reported provider and identifier: exact match,
  then identifier-only, then provider defaults.
- `HarnessProfileConfig` is the YAML/JSON form (`from_dict` / `to_dict`). `"module:Class"`
  refs import code when loaded: trusted config only.
- Packages can ship profiles through entry points `deepagents.harness_profiles` and
  `deepagents.provider_profiles`. Load order: built-ins, then plugins, then your own calls.

**Provider profile** (`ProviderProfile`): construction defaults for string models only:
`init_kwargs` (e.g. temperature, timeout), `pre_init` (e.g. check credentials),
`init_kwargs_factory` (kwargs computed at construction). Most code doesn't need one.

## Structured output

`response_format=` takes a Pydantic model (or another LangChain structured-output spec).
The validated object is returned under `result["structured_response"]`; messages are still
in `result["messages"]`.

## Multimodal input

- User messages take standard content blocks (images, audio, video, files) when the model
  supports them. `read_file` returns media blocks for images, video, audio, PDF and
  PowerPoint. With `deepagents[video]` it samples frames from video.
- Summarization keeps only **text**: media in summarized turns is gone from context, except
  what the summary says about it. Offloading measures text tokens only.
- For media-heavy runs: store files in a backend and pass paths, avoid base64 in long
  threads, give image inspection to a subagent that returns text, and use a custom token
  counter if the provider bills images heavily.

## Deep Agents vs the Claude Agent SDK (from the docs, written by LangChain)

| | Deep Agents | Claude Agent SDK |
|---|---|---|
| Models | any tool-calling chat model | Claude only |
| Agent vs sandbox | agent inside a sandbox, or outside using a sandbox as a tool | agent inside the sandbox |
| Serving | Agent Server (threads, runs, streaming, auth) or LangSmith Managed Agents | build your own server |
| Multi-tenancy | scoped threads, per-user sandboxes, RBAC in Agent Server | build it yourself |
| Licence | MIT | MIT SDK, proprietary Claude Code |

LangChain wrote the comparison on 2026-04-16. Treat it as their view and check claims that
matter.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
