# Deep Agents Code (`dcode`): the terminal coding agent

Deep Agents Code is LangChain's coding agent for the terminal, built on the Deep Agents SDK. The
package is `deepagents-code`, and it installs two command names, `dcode` and `deepagents-code`.
It has its own version line, separate from the SDK's: `dcode --version` prints both. This page
covers installing it and the first run, approval modes, where config lives, providers and keys,
MCP, hooks, plugins and Python extensions, memory and skills, subagents, goals and rubrics,
remote sandboxes, and a flag table. It is not about building agents in Python with the SDK.
Anything that runs a command or reads a secret is marked **runs code** or **reads secrets**, and
[Security surface](#security-surface) gathers them in one place.

Sources, all under `https://docs.langchain.com/oss/deepagents/code/` (these pages have no
`/python/` segment): [overview](https://docs.langchain.com/oss/deepagents/code/overview),
[quickstart](https://docs.langchain.com/oss/deepagents/code/quickstart),
[cli-reference](https://docs.langchain.com/oss/deepagents/code/cli-reference),
[approval-modes](https://docs.langchain.com/oss/deepagents/code/approval-modes),
[configuration](https://docs.langchain.com/oss/deepagents/code/configuration),
[config-file](https://docs.langchain.com/oss/deepagents/code/config-file),
[credentials](https://docs.langchain.com/oss/deepagents/code/credentials),
[providers](https://docs.langchain.com/oss/deepagents/code/providers),
[mcp-tools](https://docs.langchain.com/oss/deepagents/code/mcp-tools),
[hooks](https://docs.langchain.com/oss/deepagents/code/hooks),
[plugins](https://docs.langchain.com/oss/deepagents/code/plugins),
[extensions](https://docs.langchain.com/oss/deepagents/code/extensions),
[memory-and-skills](https://docs.langchain.com/oss/deepagents/code/memory-and-skills),
[subagents](https://docs.langchain.com/oss/deepagents/code/subagents),
[goals-and-rubrics](https://docs.langchain.com/oss/deepagents/code/goals-and-rubrics),
[remote-sandboxes](https://docs.langchain.com/oss/deepagents/code/remote-sandboxes). Release notes
are in the [changelog](https://github.com/langchain-ai/deepagents/blob/main/libs/code/CHANGELOG.md).

## Install and first run

```bash
curl -LsSf https://langch.in/dcode | bash      # runs code: a remote install script, uses uv
dcode                                         # interactive TUI
```

- The installer reads `DEEPAGENTS_CODE_VERSION` (an exact pin), `DEEPAGENTS_CODE_PRERELEASE`,
  `DEEPAGENTS_CODE_EXTRAS` (for example `"groq,fireworks"`) and `DEEPAGENTS_CODE_PYTHON` (default
  3.13). Pin the version on shared or fleet machines. The script also runs as root under MDM.
- Windows has no official support; use WSL.
- First run: `/auth` to add a provider key, then type a task. File edits come up as diffs for
  your approval. OpenAI, Anthropic and Google work out of the box. Install other providers with
  `dcode --install <extra>` or `/install <extra>`.
- To uninstall, run `uv tool uninstall deepagents-code`. That leaves `~/.deepagents/` (config,
  sessions, stored keys) in place; delete it yourself if you mean to.
- **Runs code:** the tool updates itself by default. At each session start it checks PyPI and
  upgrades. Turn this off with `[update] auto_update = false` or `DEEPAGENTS_CODE_AUTO_UPDATE=0`,
  or stop the checks altogether with `[update] check = false` or `DEEPAGENTS_CODE_NO_UPDATE_CHECK=1`.

In the TUI, `!` switches to shell mode (**runs code**). `@file` pulls a file into the prompt,
`@@` refers to an earlier thread, `Shift+Tab` cycles approval modes, `Ctrl+G` opens
`$VISUAL`/`$EDITOR`, and `Esc` interrupts.

## Approval modes

Gated actions are file writes and deletes (`write_file`, `edit_file`, `delete`), shell
(`execute`), web access (`web_search`, `fetch_url`) and subagent dispatch (`task`). Reads (`ls`,
`read_file`, `glob`, `grep`) are never gated.

| Mode | How to get it | Behaviour |
|---|---|---|
| Manual (default) | default; `[startup] mode = "manual"` | Prompts before every gated action |
| Auto | `-y` / `--auto-approve`; `[startup] mode = "auto"` | Routine actions pass. A classifier model reviews the rest against your request. After repeated denials or failures it hands back to you |
| YOLO | `--yolo`; `[startup] mode = "yolo"` | No review at all. Asks for a one-time risk acknowledgement, stored locally |

- Auto is a heuristic, **not containment**. It does not review what happens inside delegated
  subagents or in broader `js_eval` fan-out. It also takes MCP `readOnlyHint` annotations on
  trust.
- Auto and YOLO work in interactive sessions only. With `-n` or piped input, `-y` and `--yolo`
  are ignored; shell access then comes only from `-S`, and MCP tools without a valid read-only
  annotation are refused. A remote `--sandbox` turns Auto into Manual; YOLO stays available there
  behind its acknowledgement.
- Which model classifies, in order: `/auto model` → `--auto-classifier-model` →
  `DEEPAGENTS_CODE_AUTO_CLASSIFIER_MODEL` → `[models].auto_classifier` → a fast default per
  provider → the main model. Each review has 20 s by default (`[models].auto_classifier_timeout`,
  1–300).
- The config-file page says `mode = "auto"` needs `DEEPAGENTS_CODE_EXPERIMENTAL=1`; the
  approval-modes page doesn't mention it. If Auto won't start from config, try setting it.
- `[startup] yolo_switcher = false` drops YOLO from the `Shift+Tab` cycle. With no flag or
  config, the last Manual or Auto choice is restored; YOLO is never restored.

## Shell and filesystem tools (headless)

**Runs code.** In non-interactive mode the shell is off until you allow commands with `-S`.

| Flag | Effect |
|---|---|
| `-S "pytest,git,make"` | Pre-approves only these commands (also `DEEPAGENTS_CODE_SHELL_ALLOW_LIST`) |
| `-S recommended` | A curated set of safe commands |
| `-S all` | Any command, with no human in the loop. Avoid it outside a sandbox |
| `--allow-fs-tools ls,read_file,glob,grep` | Exposes only these filesystem tools. The list must include `read_file`; without `execute` there is no shell, whatever `-S` says |

`-S` decides which commands `execute` may run. `--allow-fs-tools` decides whether `execute` is
there at all. In `-n`, commands on the `-S` list run without asking. `--startup-cmd CMD` runs a
local command before the first prompt (a 60 s limit under `-n`). Its output is shown to you but
is not passed to the agent; pipe it in if the agent needs it.

## Files and config

| Path | What |
|---|---|
| `~/.deepagents/config.toml` | User config (TOML). Override the root with `DEEPAGENTS_HOME` |
| `~/.deepagents/.env` | Global dotenv. The nearest project `.env` wins over it; shell exports beat both |
| `~/.deepagents/.mcp.json`, `~/.deepagents/hooks.json` | User MCP servers and hooks (always trusted) |
| `~/.deepagents/<agent>/` | Per-agent `AGENTS.md`, `skills/`, `memories/`, `agents/` (default agent: `agent`) |
| `~/.deepagents/.state/` | `sessions.db`, `history.jsonl`, `auth.json`, `chatgpt-auth.json`, `mcp-tokens/`, `hooks_trust.json` |
| `/etc/dcode/managed_config.toml` (Linux) | Admin policy that outranks the user's. macOS: `/Library/Application Support/dcode/`; Windows: `<ProgramData>\dcode\` |

Order for most keys: managed config → `DEEPAGENTS_CODE_<NAME>` env → the plain env var →
`config.toml` → the built-in default. To see the value in force and where it came from, run
`dcode config show` or `dcode config get <key>`; `dcode config path` lists the files and whether
each exists. Secrets show only as configured or not configured.

Keys worth knowing:

| Key | Purpose |
|---|---|
| `[models] default`, `recent`, `summarization_default`, `auto_classifier`, `allowed` | Model choice. A plain `/model` switch writes `recent`; `/model --default` or `Ctrl+S` writes `default`. `allowed` takes `provider:model` or `provider:*`; an empty list blocks every model |
| `[models.providers.<name>]` `api_key_env`, `base_url`, `base_url_env`, `models`, `class_path`, `params` | Provider setup. `params` holds constructor kwargs, with per-model sub-tables |
| `[retries] max_retries` (also `[retries.<provider>]`) | Retries on transient errors (default 5) |
| `[startup] mode`, `yolo_switcher`, `read_project_dotenv` | Approval mode at launch; whether to load a project `.env` |
| `[interpreter] enable_interpreter`, `ptc`, `ptc_acknowledge_unsafe`, `timeout_seconds`, `memory_limit_mb` | The QuickJS `js_eval` tool. Its default tool access (`ptc`) is `"safe"`, meaning read-only |
| `[mcp] tool_timeout`, `disabled_project_servers`, `enabled_project_server_approvals` | MCP call timeout (120 s) and the per-project trust records |
| `[runtime] recursion_limit` | LangGraph steps per turn (25–100000). Unset means the server default |
| `[threads] auto_rename`, `rename_model`, `max_resume_age`, `resume_after`, `compact_on_resume_threshold` | Thread naming, how old a thread may be to resume, and when to offer compaction on resume |
| `[memory] auto_save` | `false` keeps memory loading but stops unprompted saves |
| `[tracing] langsmith_redact`, `git_attribution` | LangSmith secret redaction (on by default); git labels on traces |
| `[warnings] session_cost_threshold_usd` | Warns once per thread past this many dollars (default $50) |
| `[update] auto_update`, `check`, `prices_auto_update` | Self-update and the pricing catalog refresh |
| `[sandboxes] default`, `[sandboxes.providers.<name>]` | The provider used by a bare `--sandbox`, and custom providers |
| `[extensions] enabled`, `trust`, `extra_paths` | Python extension discovery |
| `[skills] extra_allowed_dirs` | Extra roots that skill symlinks may point into |

Managed policy fails closed. If any of `models.allowed`, `shell.allow_list`, `startup.mode`,
`sandboxes.default`, `interpreter.ptc` and a few other keys holds an invalid value, startup stops
with exit code 78. Note that a managed `[sandboxes].default` does not force a sandbox; it only
picks the backend when someone passes `--sandbox`.

## Providers and credentials

Write models as `provider:model`, as in `dcode --model anthropic:claude-opus-4-8`. Without
`--model`, the choice falls through `[models].default`, then `[models].recent`, then the first of
`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_CLOUD_PROJECT` set in the
environment. Other providers ship as extras (`dcode --install groq|fireworks|ollama|vertex|nvidia|…`)
and read their usual variables (`GROQ_API_KEY`, `OPENROUTER_API_KEY`, `AWS_ACCESS_KEY_ID`, …). For
OpenAI- or Anthropic-compatible gateways, set `base_url` and `api_key_env` under
`[models.providers.openai]` or `.anthropic`; a gateway with Chat Completions only also needs
`use_responses_api = false` in `params`. To use a ChatGPT subscription instead of a key, pick the
`openai_codex` provider in `/auth`, which signs in through the browser.

**Reads secrets.** Where a key comes from, first match wins:

1. `DEEPAGENTS_CODE_<VAR>`, such as `DEEPAGENTS_CODE_OPENAI_API_KEY`, which applies to dcode
   alone. Set it empty to stop dcode using a key your shell exports.
2. A key stored with `/auth` or `dcode auth set`, kept in `~/.deepagents/.state/auth.json`.
3. The plain variable (`OPENAI_API_KEY`), from the shell or a `.env`.

A key and its `base_url` resolve as a pair. Storing your own key with `/auth` (or setting the
`DEEPAGENTS_CODE_` pair) drops a gateway endpoint exported by the environment. A literal
`base_url` in `config.toml` still wins, though.

```bash
echo "$ANTHROPIC_API_KEY" | dcode auth set anthropic       # stdin, so it stays out of history
dcode auth set openai --from-env OPENAI_API_KEY
dcode auth list        # where each provider's key resolves from
dcode auth remove anthropic
```

`dcode auth set` won't run on an interactive terminal; give it the key on stdin or use
`--from-env`. MCP `env`/`headers` values are another way secrets get in (see MCP below).

**Project `.env` risk.** dcode loads the nearest project `.env` by default. It does block keys
that could hijack execution in dotenv files, among them `PATH`, `LD_PRELOAD`, `PYTHONPATH`,
`GIT_SSH_COMMAND` and `DEEPAGENTS_HOME`. A project `.env` also cannot set
`DEEPAGENTS_CODE_AUTO_CLASSIFIER_MODEL`, `DEEPAGENTS_CODE_FORKED_SUBAGENTS` or the variables that
trust MCP servers. Before opening an untrusted repo, set `DEEPAGENTS_CODE_READ_PROJECT_DOTENV=0`,
or better, work in a remote sandbox.

Web search uses Tavily: add the key through `/auth` or set `TAVILY_API_KEY`. LangSmith tracing
starts on the launch after you add a LangSmith key in `/auth`, and it uploads your prompts and tool I/O. Turn it
off for one run with `--no-tracing` or for good with `DEEPAGENTS_CODE_LANGSMITH_TRACING=false`.

## MCP tools

| Location (lowest → highest) | Scope |
|---|---|
| `~/.deepagents/.mcp.json` | User; always trusted |
| `<project>/.deepagents/.mcp.json` | Project; needs approval |
| `<project>/.mcp.json` | Project, in the same format Claude Code reads; needs approval |
| `--mcp-config PATH` | Added on top for this run |

Each `mcpServers.<name>` entry is either stdio (`command`, `args`, `env`, `cwd`) or remote
(`"type": "http"` or `"sse"`, `url`, `headers`). Within each server, filter with
`allowedTools` or `disabledTools` (one or the other); globs work. String values expand
`${VAR}` and `${VAR:-default}` from the parent shell. When the same name appears in two files,
the higher file's entry replaces the lower one outright; fields are not merged.

**Runs code and reads secrets.** A stdio server is a local process running as you, and a remote
server's headers can carry your `${VAR}` values to its URL. So project servers are denied until
you approve them. The interactive prompt shows the resolved command or URL, and a saved approval
is tied to a fingerprint of the server's definition, so any change brings the prompt back. Under
`-n`, unapproved project servers are skipped unless you pass `--trust-project-mcp`. To always
refuse a server by name, list it in `[mcp].disabled_project_servers`; refusals win over
approvals. Treat `DEEPAGENTS_CODE_DANGEROUSLY_ENABLE_PROJECT_MCP_SERVERS` as dangerous, as its
name says: it approves by name in every project.

For OAuth, set `"auth": "oauth"` on a remote entry and run `dcode mcp login <server>`. Tokens
land in `~/.deepagents/.state/mcp-tokens/` (directory mode 0700, files 0600). In the TUI, `/mcp`
shows each server's status (`ok`, `unauthenticated`, `untrusted`, …), and `/tools` and
`dcode tools list` show the tool set in force. `--no-mcp` turns MCP off entirely.

## Hooks

**Runs code.** Hooks are shell commands that run on lifecycle events, with your permissions.

- Files: `~/.deepagents/hooks.json` (user), `<project>/.deepagents/hooks.json` (project, loaded
  only once you trust the workspace) and plugin `hooks/hooks.json`. Headless runs never ask
  about trust: add `--trust-project-hooks` to opt in. Enabling a plugin is all the consent its
  hooks get.
- Shape: `{"hooks": {"<Event>": [{"matcher": "...", "hooks": [{"type": "command", "command": "...", "timeout": 600}]}]}}`.
  `argv` runs without a shell. The default timeout is 600 s, or 30 s for `UserPromptSubmit`.
- Events: `SessionStart`, `UserPromptSubmit`, `SessionEnd`, `PermissionRequest`, `Notification`,
  `PreToolUse`, `PostToolUse`, `PreCompact`, `Stop`, `SubagentStart`, `SubagentStop`. Matchers
  see public tool names (`Bash`, `Write`, `Edit`, `Read`, `mcp__<server>__<tool>`), not internal ones.
- Handlers get the payload as JSON on stdin. Exit 0 with JSON on stdout applies a decision.
  Exit 2 means something different per event, with stderr as the message: it denies for
  `PreToolUse` and `PermissionRequest`, blocks for `UserPromptSubmit` and `PreCompact`, keeps the
  turn going for `Stop`, and adds feedback or context for `PostToolUse` and `SubagentStop`. For
  the other events it is only a diagnostic. Any other non-zero exit logs a warning and continues.
- In `PreToolUse`, decisions combine as `deny > ask > allow`. A `Stop` hook that returns
  `"decision": "block"` keeps the turn going, up to eight times in a row; check
  `stop_hook_active` so it can't loop forever.
- Handlers don't see any environment variable whose name contains `KEY`, `TOKEN`, `SECRET`,
  `PASSWORD` or `APIKEY`. Hooks that need a secret must fetch it themselves, e.g. from a
  secret store.
- `hooks.json` is read once per session; run `/reload` to pick up edits.

## Plugins and Python extensions

**Runs code.** A plugin can bundle skills, MCP servers, hooks and Python extensions. The format
follows Claude's and Codex's manifests (`.claude-plugin/plugin.json` or
`.codex-plugin/plugin.json`) and their marketplaces.

```bash
dcode plugin marketplace add acme/plugins       # owner/repo, HTTPS git or JSON URL, or a local path
dcode plugin list --json
dcode plugin install code-review@acme-tools
dcode plugin disable code-review@acme-tools     # also: enable, uninstall, marketplace remove
```

In the TUI, `/plugins` does the same. Run `/reload` to pick up skills, MCP servers and hooks, or
`/restart` when extensions changed. Plugin skills are called as
`/skill:<plugin>@<marketplace>:<skill>`. Plugins that opt in update themselves; turn that off
with `[plugins].auto_update = false` or `DEEPAGENTS_CODE_PLUGIN_AUTO_UPDATE=false`.

Python extensions are experimental: they need `DEEPAGENTS_CODE_EXPERIMENTAL=1`. An extension is a
file that defines `async def extension(d: ExtensionAPI)` and calls `register_tool`,
`register_middleware`, `register_backend_route` or `on_shutdown`. Load one with
`-e PATH` / `--extension PATH`, or from `~/.deepagents/extensions/`, `[extensions].extra_paths`,
plugins, or `<project>/.deepagents/extensions/`. Project extensions need trust:
`--trust-project-extensions`, or `[extensions].trust` set to `ask`, `always` or `never`.
**Extension tools are not added to the approval map**, so a tool doing sensitive work has to
enforce its own policy. `/extensions` lists what loaded.

## Memory and skills

- **Instructions are cumulative:** the base prompt, then `~/.deepagents/<agent>/AGENTS.md`, then
  `.deepagents/AGENTS.md`, then the repo-root `AGENTS.md`.
- **Auto-memory:** the agent writes topic files to `~/.deepagents/<agent>/memories/`. `/remember`
  forces a save. Each `-a NAME` agent keeps its own memory.
- **Skills** follow the Agent Skills spec (a `SKILL.md` with `name` and `description`). Search
  order, lowest to highest: `~/.deepagents/<agent>/skills/`, `~/.agents/skills/`,
  `.deepagents/skills/`, `.agents/skills/`. `~/.claude/skills/` and `.claude/skills/` are
  experimental extras. On a name clash the higher directory wins outright.
- Skills are listed at startup by frontmatter and read only when a task matches. Call one with
  `/skill:<name> [args]` or `--skill NAME`, and manage them with
  `dcode skills list|create|info|delete [--project]`.
- A skill symlink that resolves outside those roots gets an approval prompt; headless runs refuse
  it unless the target is listed in `[skills].extra_allowed_dirs`.

## Subagents

Write a custom synchronous subagent as `.deepagents/agents/<name>/AGENTS.md` (project) or
`~/.deepagents/<agent>/agents/<name>/AGENTS.md` (user; the project file wins). Its YAML
frontmatter takes `name`, `description` and an optional `model: provider:model`, and the body
becomes its system prompt. A subagent always gets the main agent's tools; restricting `tools`,
`middleware` or `interrupt_on` takes the SDK. Name it `general-purpose` to replace the built-in
one, which is the usual way to delegate to a cheaper model.

The built-in `general-purpose` subagent forks the parent's conversation by default; set
`DEEPAGENTS_CODE_FORKED_SUBAGENTS=false` (shell or global `.env` only) to isolate it. Ask for a
"workflow" and the agent writes a script that fans out over `task()` in the JS interpreter (these
are dynamic subagents). Users can't run async subagents.

## Goals and rubrics

| Command | Use |
|---|---|
| `/goal <objective>` | The agent drafts acceptance criteria and you review them. The goal then lasts across turns until it is completed, blocked, paused or cleared |
| `/goal amend <feedback>`, `pause`, `resume`, `show`, `clear` | Change or manage the goal in flight |
| `/rubric set <criteria>` / `next <criteria>` / `file <path>` | Criteria you already know: every turn, the next turn only, or from a file |
| `--rubric TEXT` or `--rubric @acceptance.md` | The headless form (`-n` or piped stdin), with `--rubric-model` and `--rubric-max-iterations` |

Manual mode always asks you to review drafted criteria. Auto asks too, unless
`goals.auto_accept_criteria = true`. YOLO applies them without review.

## Remote sandboxes

With `--sandbox`, the agent's tools (files and `execute`) run remotely while the model loop stays
on your machine.

| Provider | Install | Credentials |
|---|---|---|
| `langsmith` | included | `LANGSMITH_API_KEY` |
| `agentcore` | `dcode --install agentcore` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` |
| `daytona` | `dcode --install daytona` | `DAYTONA_API_KEY` |
| `modal` | `dcode --install modal` | `modal setup` |
| `runloop` | `dcode --install runloop` | `RUNLOOP_API_KEY` |
| `vercel` | `dcode --install vercel` | `VERCEL_TOKEN`, `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID` |
| `e2b` (third party) | `dcode --install langchain-e2b --package` | `E2B_API_KEY` |

- `--sandbox-id ID` reattaches to an existing sandbox, which is then neither created nor deleted.
  `--sandbox-snapshot-name NAME` works with langsmith, daytona, runloop and third-party providers
  that declare snapshot support. It can't be combined with `--sandbox-id`.
- A bare `--sandbox` takes `[sandboxes].default` from config. Put it last on the command line,
  or it swallows the next word as its value.
- **Reads secrets:** `--sandbox-setup ./setup.sh` runs inside the sandbox, but `${VAR}` in the
  script is filled in from your local environment, so any token it names is copied into the
  sandbox. Use short-lived tokens.
- **Runs code:** custom providers (`[sandboxes.providers.<name>] class_path`) and custom model
  providers (`[models.providers.<name>] class_path`) import any Python you name.
- A sandbox doesn't stop prompt injection. Keep approvals on when the input is untrusted.

## Security surface

| Surface | Risk | Control |
|---|---|---|
| `curl … \| bash` installer, auto-update | Remote code at install and on every start | `DEEPAGENTS_CODE_VERSION` pin; `[update] auto_update = false` |
| `execute`, `!`, `--startup-cmd` | Local shell | Manual mode; `-S` list; `--allow-fs-tools` without `execute` |
| `-S all`, `--yolo` | Anything runs without review | Avoid outside a sandbox; managed `startup.yolo_switcher = false` |
| Hooks, stdio MCP, plugins, extensions | Code from config or from the repo | Workspace or project trust; `--trust-project-mcp`, `--trust-project-hooks`, `--trust-project-extensions` only for repos you trust |
| `class_path` (models, sandboxes) | Imports any module | Keep `config.toml` yours alone |
| `[interpreter] ptc = "all"` | REPL tool calls skip approvals | Keep `"safe"` |
| Project `.env`, `.mcp.json` headers | Steers the environment, leaks `${VAR}` | `DEEPAGENTS_CODE_READ_PROJECT_DOTENV=0`; refuse unknown servers |
| `~/.deepagents/.state/` | Keys, OAuth tokens, sessions | `rm` the file named in the [configuration](https://docs.langchain.com/oss/deepagents/code/configuration) cleanup table |
| LangSmith tracing | Uploads prompts and tool I/O | `--no-tracing`; keep `langsmith_redact` on |

## Commands and flags

| Command or flag | Purpose |
|---|---|
| `dcode -n "TASK"` / `echo … \| dcode` | Headless run on a fresh thread (piped input is capped at 10 MiB) |
| `-q`, `--no-stream` | Print only the answer, whole, for piping |
| `--max-turns N`, `--timeout SECONDS` | Limits for CI (`-n` or piped stdin); exit code 124 when hit |
| `-M` / `--model`, `--model-params JSON`, `--default-model`, `--clear-default-model` | Model for this run, constructor kwargs, the saved default |
| `--summarization-model`, `--max-retries N`, `--profile-override JSON`, `--recursion-limit N` | Compaction model, retry budget, model profile fields, step budget |
| `-a` / `--agent NAME`, `-r` / `--resume [ID]`, `-m` / `--message TEXT` | Named agent, resume a thread, first prompt |
| `-y`, `--yolo`, `-S LIST`, `--allow-fs-tools LIST` | Approval mode and tool scope |
| `--skill NAME`, `--rubric`, `--sandbox [TYPE]` | Start with a skill, a rubric or a sandbox |
| `--mcp-config PATH`, `--no-mcp`, `--trust-project-mcp`, `--no-tracing` | MCP and tracing for this run |
| `--install NAME [--package] [--yes]`, `dcode uninstall NAME`, `dcode update` | Extras and updates |
| `--acp` | Run as an ACP server on stdio, for Zed and similar editors |
| `dcode doctor`, `dcode config show\|get\|list\|path` | Health check; settings and where they come from |
| `dcode auth list\|status\|set\|remove\|path` | Stored credentials |
| `dcode threads list\|delete`, `dcode agents list\|reset`, `dcode skills …`, `dcode tools list` | Admin; add `--json`, and `--dry-run` on deletes |
| `dcode mcp login [NAME]`, `dcode mcp config` | MCP OAuth; where MCP config is looked for |
| `dcode completion bash\|zsh\|fish` | Shell completion |
| `/model`, `/effort`, `/auth`, `/mcp`, `/tools`, `/context`, `/context-doctor`, `/cost` | Common slash commands |
| `/offload` (`/compact`), `/clear`, `/threads`, `/remember`, `/reload`, `/restart` | Context and session upkeep |

Checked against the docs of 2026-12-14 (Deep Agents Code 0.1.x; the SDK, `deepagents`, was 0.7.53).
