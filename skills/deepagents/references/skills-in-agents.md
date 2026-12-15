# Agent Skills in Deep Agents

How a deep agent finds, loads and uses Agent Skills (`SKILL.md` directories per
https://agentskills.io/specification): the `skills=` sources and how they resolve on a backend,
progressive disclosure through `SkillsMiddleware`, skill-scoped tools, pinning, reloading, per-tenant
libraries, read-only versus writable skills, running skill scripts in a sandbox, and giving
subagents their own skills. For writing a good `SKILL.md` in general, use the `skill` skill; this
file covers what Deep Agents adds or changes. Source:
https://docs.langchain.com/oss/python/deepagents/skills (with
https://docs.langchain.com/oss/python/deepagents/context-engineering for prompt placement).

## The model

| Level | Loaded | When |
|---|---|---|
| 1. Metadata | `name` + `description` from each skill's frontmatter | At start-up, for every skill, into the system prompt |
| 2. Instructions | The full `SKILL.md` body, via `read_file` | When the agent decides a skill matches (or you pin it) |
| 3. Resources | Files under `scripts/`, `references/`, `assets/` | Only when the body tells the agent to open or run them |

- `SkillsMiddleware` does levels 1 and 2; level 3 is plain filesystem tool use by the model.
- Passing `skills=` adds `SkillsMiddleware` to the stack **after** your middleware and just before
  prompt caching, so it sees the summarized conversation and the model actually called.
- Skills vs memory vs tools: memory (`AGENTS.md`) is always in the prompt; skills only when relevant;
  tools are callable every turn. Put always-true conventions in memory, procedures in skills.

## Sources and paths

```python
from deepagents import create_deep_agent
from deepagents.backends.filesystem import FilesystemBackend

backend = FilesystemBackend(root_dir="/srv/my-project", virtual_mode=True)
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=backend,
    skills=["/skills/"],          # a directory of skill folders
    # skills=["/skills/pdf/"],    # or one skill folder (deepagents>=0.7.45)
)
```

Rules:

- **Each entry is a path on the backend**, forward slashes, relative to the backend root (for
  `FilesystemBackend`, relative to `root_dir`; `virtual_mode=True` keeps paths inside it).
- An entry is either a folder of skill folders or one skill folder. **An entry matching neither
  layout loads nothing and raises nothing.**
- **Last source wins** on a name clash: list sources from lowest to highest precedence (base →
  team → project).
- **The SDK scans nothing by itself.** `~/.deepagents/…` and `~/.agents/…` are Deep Agents Code
  conventions; to mimic them, pass those paths explicitly in order.
- `name` must match the folder name (lowercase, digits, hyphens, ≤64 chars); `description` ≤1,024
  chars. A `SKILL.md` over **10 MB is skipped** at discovery.
- Omit `skills` and no skills load; no middleware is added.

Getting files onto the backend:

| Backend | How skills get there |
|---|---|
| `StateBackend` (default) | In the run input: `invoke({"messages": [...], "files": {"/skills/x/SKILL.md": create_file_data(text)}})`. Raw strings are rejected |
| `StoreBackend` | `backend.upload_files([(path, bytes)])`, or `store.put(namespace, key, create_file_data(text))` from app code |
| `FilesystemBackend` | Already on disk under `root_dir`, or `backend.upload_files(...)` |
| Sandbox | Copy them in before the run (see below) |

## Example: main agent plus a subagent with its own skills

```text
skills/
  main/
    release-notes/SKILL.md
  researcher/
    arxiv-search/
      SKILL.md
      scripts/search.py
```

```markdown
---
name: arxiv-search
description: Search arXiv for research papers. Use when the user asks about academic papers,
  preprints, recent research or scientific literature.
---

# arxiv-search

1. Run `scripts/search.py "<query>"`.
2. Report title, authors, a two-line abstract summary and the link for each hit.
3. If asked about one paper, fetch its full abstract.
```

```python
from deepagents import create_deep_agent

researcher = {
    "name": "researcher",
    "description": "Finds and summarizes papers on a topic.",
    "system_prompt": "You are a researcher. Return a short, cited summary.",
    "tools": [web_search],
    "skills": ["/skills/researcher/"],   # only this subagent sees these
}

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=backend,                      # a sandbox, if scripts must run
    skills=["/skills/main/"],             # main agent + general-purpose subagent
    subagents=[researcher],
)
```

| Agent | Skills it sees |
|---|---|
| Main agent | Its own `skills=` |
| General-purpose subagent | **Inherits** the main agent's `skills=` automatically |
| Custom (declarative) subagent | **Nothing inherited**: only the `skills` key in its own spec |

Skill state is isolated both ways: the main agent does not see subagent skills either.

## Skill-scoped tools (`deepagents>=0.7.22`)

A skill can bring tools whose schemas stay out of the prompt until the skill is read. This is a
Deep Agents extension, read from the spec's free-form `metadata`; it is **not** `allowed-tools`
(which pre-approves, not adds).

```yaml
metadata:
  include_tools: list_issues create_issue   # space-separated STRING; a YAML list matches nothing
```

Build `SkillsMiddleware` yourself (instead of `skills=`) so you can attach the tools:

```python
from deepagents.middleware import SkillsMiddleware

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=backend,
    middleware=[SkillsMiddleware(backend=backend, sources=["/skills/"],
                                 tools=[list_issues, create_issue])],
)
```

- `tools=` can also be a **resolver** `fn(name, runtime) -> list[BaseTool]`: map readable names to
  generated MCP tool names, expand one name (`linear`) to a whole server's tools, or choose tools per
  user from `runtime.context`. It runs on every model call after the read: keep it fast. An async
  resolver means calling the agent with `ainvoke`/`astream`.
- **Gated:** before the agent reads that `SKILL.md`, a call to the tool fails as unknown, even if
  the model guesses it.
- **Summarization can drop the read**, and the tool disappears until the skill is read again.
- A name that matches a tool already on the agent (including built-ins like `edit_file`) uses the
  agent's tool. Unmatched names are logged at `DEBUG` on the `deepagents` logger only.

| Where the tool is passed | Before the skill is read | After |
|---|---|---|
| `SkillsMiddleware(tools=...)` | Hidden; calls fail | Visible |
| Agent `tools`, with `extras={"defer_loading": True}` + `ProviderToolSearchMiddleware()` | Findable by provider tool search | Visible without search |
| Agent `tools`, plain | Visible (so `include_tools` does nothing) | Visible |

On models that accept new tools mid-conversation the tool is added after the read and the prompt
cache survives; on others it goes into the request's `tools` and the cache is invalidated.

## Pinning (`deepagents>=0.7.23`)

When the user picks a skill (a `/name` command, a menu), skip the model's choice:

```python
agent.invoke(
    {"messages": [{"role": "user", "content": "How do I add a checkpointer?"}],
     "pinned_skills": ["langgraph-docs"]},
    config={"configurable": {"thread_id": "1"}},
)
```

- Each pinned skill is appended as a `HumanMessage` holding the body (no frontmatter) wrapped in
  `<skill name=… path=…>`; notification source `"pinned_skill"`; `additional_kwargs["skill"]` holds
  `name`, `path`, `description` for UI labels.
- Pinning unlocks the skill's tools like a read does.
- Unknown names and unreadable files are skipped silently (debug log). Parsing `/name` out of the
  user's text is your app's job.
- The pinned text is frozen; pinning again appends the current version.

## Reloading (`deepagents>=0.7.16`)

**Skills are loaded once per thread and kept in state.** With a checkpointer (always, on Agent
Server) later edits never reach that thread; locally without one, every run reloads, which hides
the problem until deploy.

```python
agent.invoke({"messages": [...], "skills_metadata": None}, config=config)  # reload + run
agent.update_state(config, {"skills_metadata": None})                       # reset between runs
```

- **Use `None`, never `[]`.** An empty list means "loaded, found nothing" and the thread sees no
  skills from then on.
- From middleware, reset in `after_agent`, not `after_model` (a mid-run reset leaves the remaining
  calls with no skills listed). Subclass `AgentMiddleware[SkillsState]` with
  `state_schema = SkillsState` (`from deepagents.middleware import SkillsState`).
- A reload that finds a different set changes the system prompt and breaks the prompt cache for
  that thread; an identical set costs nothing.

## Choosing which skills a run sees

| Need | Technique |
|---|---|
| Role or request type picks a library | Build the `skills` list before `create_deep_agent` (e.g. `SKILLS_BY_ROLE[role]`), typically in a graph factory |
| Same path, different files per tenant/user | Keep `skills=["/skills/"]`; route `/skills/` to `StoreBackend(namespace=lambda rt: (rt.server_info.assistant_id, rt.server_info.user.identity))` |
| Shared approved set + personal editable set | Route `/skills/approved/` to an org namespace and `/skills/editable/` to a user namespace; pass both |
| Several libraries at once | `skills=["/skills/org/", "/skills/team/", "/skills/request/"]` |

## Permissions

```python
from deepagents import FilesystemPermission, create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/skills/approved/": StoreBackend(namespace=lambda rt: ("approved-skills", rt.context.org_id)),
            "/skills/editable/": StoreBackend(namespace=lambda rt: ("editable-skills", rt.server_info.user.identity)),
        },
    ),
    skills=["/skills/approved/", "/skills/editable/"],
    permissions=[FilesystemPermission(operations=["write"], paths=["/skills/approved/**"], mode="deny")],
)
```

- Agents may write skills by default if the backend allows. Deny writes on curated libraries.
- To approve each write: `mode="interrupt"` on the rule (`deepagents>=0.6.8`) or
  `interrupt_on={"write_file": True, "edit_file": True}`; **both need a checkpointer** to pause
  and resume.
- With the store-routed paths, seed keys **without** the route prefix (`/company-policies/SKILL.md`).

## Running skill scripts

- Any backend can *read* a script; only a **sandbox backend** (with `execute`) can run it.
- **Skill files stored outside the sandbox are invisible inside it.** Copy them in with custom
  middleware: `before_agent`/`abefore_agent` uploads from the store (`sandbox.aupload_files`),
  `after_agent` downloads edits back if the agent may change skills.
- **Gotcha:** upload to the sandbox backend itself, not to the `CompositeBackend`; the composite
  would route `/skills/` writes back to the store.
- Validate store keys before upload (reject `..` and glob characters).

## Troubleshooting

| Symptom | Check |
|---|---|
| Skill never used | Description says what *and* when, with matchable keywords; no overlapping skill; path is in `skills`; or pin it |
| Skill missing from the prompt | Path layout and slashes; `name` = folder name; file < 10 MB; a later source shadowing it |
| Edits ignored | Thread already loaded skills: reset `skills_metadata` to `None` |
| Supporting file not found | Referenced from `SKILL.md` by a path relative to the skill root; exists on the backend; copied into the sandbox |
| Skill tool unknown | Skill read (and not summarized away); `include_tools` is a string; name matches a tool or the resolver |
| Custom subagent lacks a skill | Add `skills` to that subagent's spec |

Writing advice that matters most here: frontmatter short and the body under ~5,000 tokens (the
spec suggests < 500 lines); one workflow per skill; references one level deep from `SKILL.md`,
each with a line on what it holds and when to open it.

Checked against the docs of 2026-12-14 (deepagents 0.7.53).
