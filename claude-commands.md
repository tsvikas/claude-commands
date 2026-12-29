# Claude Code Commands and Shortcuts Cheatsheet

Categorized reference for built-in slash commands and keyboard shortcuts, by task.
Snapshot as of v2.1.358 (2026-12-24) — canonical list: <https://code.claude.com/docs/en/commands.md>

Symbols: ⚡ costs tokens · ☁️ runs in the cloud.
`<arg>` is required, `[arg]` is optional: without it a command runs with no input or opens a picker, unless its line says otherwise.
`·` separates other names and keys for the same thing; parentheses hold a condition.
Lines describe the latest Opus, Sonnet, Haiku and Fable models through Anthropic's API; older models and other providers may differ.
`Alt` is `Option` on macOS.

## Where to look

- [Set how Claude runs](#set-how-claude-runs) — model, fast mode, thinking, effort, output style, permission mode, plan mode, working directory
- [Write the prompt](#write-the-prompt) — `@file`, `!cmd`, `ultrathink`, newline, history, paste, voice
- [While Claude works](#while-claude-works) — stop, background, send now, side question, transcript, diff, focus view
- [Check the work](#check-the-work) — reviews, simplify, run, verify, browser tasks, PRs
- [Manage the conversation](#manage-the-conversation) — context, compact, clear, branch, rewind, copy, export
- [Manage sessions](#manage-sessions) — launch flags, recap, rename, resume, teleport, background, desktop, Remote Control, exit
- [Delegate & automate](#delegate--automate) — subagents, forks, workflows, goals, loops, scheduled runs
- [Artifacts](#artifacts) — artifacts, design, slides, whiteboard, motion
- [Specialist skills](#specialist-skills) — reference docs, Claude API
- [Project setup](#project-setup) — CLAUDE.md, init, memory, approvals, design sync
- [Inspect & diagnose](#inspect--diagnose) — cost, status, doctor, feedback
- [Configure](#configure) — settings, permissions, sandbox, MCP, plugins, skills, look & feel, account, integrations
- [Updates](#updates) — changelog, restart to apply an update
- [Learn](#learn) — help, lessons
- [Extras](#extras) — radio, virtual pet, stickers, passes

Also in here: [what ultracode actually does](#what-ultracode-does).

## Set how Claude runs

### Set at the start

Changing one of these mid-conversation makes the next turn slower.
Switching model, or first turning on fast mode, also re-reads the whole conversation uncached, so that turn costs more.

- `/model [model]` · `Alt+P`: switch model. In the picker, `←`/`→` set the effort and `s` keeps the choice to this session
- `/fast [on|off]` · `Alt+O`: fast mode toggle
- `Alt+T`: toggle extended thinking on older models; the latest always think

### Change any time

`/advisor`, `/output-style` and `/effort` keep the prompt cache.

- `/effort [level|auto|status]` · `←`/`→` (in the model picker): set the effort level for the current model: low/medium/high/xhigh/max (max is session-only). `status` prints it. `s` in the picker: this session only
- `Shift+Up` / `Shift+Down` · `Ctrl+X =` / `Ctrl+X -`: raise or lower the effort level for this session; the `Ctrl+X` keys are for terminals that don't pass on `Shift+Up`, such as Apple Terminal (needs feature-flag fetching)
- `/effort ultracode [on|off]` · `Tab` (in the `/effort` slider): plan a workflow for every substantive task, at the current effort level (session-only)
- `/advisor [model|off]`: second model for guidance
- `/output-style [style]`: switch output style: default, proactive, concise, explanatory, learning; saved for this project, in `.claude/settings.local.json`

### What Claude may do, and where

- `Shift+Tab` · `Alt+M` (Windows without VT input mode): cycle permission modes: auto (the default), manual, auto-accept edits, plan (like `/plan`)
- `/plan`: enter plan mode (read/explore only)
- `/plan <task>` ⚡: enter plan mode and start planning the task immediately
- `/cd <path>`: move the session to a new working directory; its project config takes effect
- `/add-dir <path>`: add a directory without moving the session
- `Ctrl+X Y` (after auto mode blocks a command, or the sandbox a site): always allow it; Claude retries
- `Ctrl+X O` (after auto mode blocks a command, or the sandbox a site): allow the command once, or the site for this session; Claude retries
- `Ctrl+X D` (after auto mode blocks a command, or the sandbox a site): deny it and go on to the next prompt

## Write the prompt

### In the message

- `@file` / `@dir` / `@server:resource`: inline a file's content, a directory listing, or an MCP resource
- `@session-name`: name another session for Claude to message
- `!<cmd>` (message prefix): run a shell command directly. Output lands in the conversation and Claude responds to it (costs a turn)
- `/skill-a /skill-b <text>`: stack up to 6 skills at the start of a message; the trailing text goes to each
- `ultrathink`: ask for deeper reasoning and run this turn at xhigh effort
- `:name:`: emoji shortcode autocomplete in the prompt

### Editing

The usual Bash line-editing keys work: `Ctrl+A`/`Ctrl+E`, `Alt+B`/`Alt+F`, `Ctrl+K`/`Ctrl+U`, `Ctrl+W`/`Alt+D`, `Ctrl+D` (with text in the prompt), `Ctrl+Y`/`Alt+Y`.
For vim keys, set Editor mode in `/config`.

- `Shift+Enter` · `Ctrl+J` · `\ Enter` · `Alt+Enter`: newline (`Shift+Enter` needs `/terminal-setup` in some terminals, `Alt+Enter` needs Option as Meta on macOS)
- `Tab` (with a suggestion showing): accept the autocomplete or the suggested prompt
- `Tab` (after a `/` typed mid-prompt): list the matching commands
- `Space` (hold or tap): dictate a prompt (needs `/voice` on)
- `Ctrl+Shift+-` · `Ctrl+_`: undo input edit
- `Ctrl+V` · `Alt+V` (Windows and WSL) · `Cmd+V` (iTerm2): paste images
- `Ctrl+S`: stash or restore prompt
- `Up` / `Down` · `Ctrl+P` / `Ctrl+N`: prompt history
- `Ctrl+R`: search prompt history; `Ctrl+S` there cycles the scope: session, project, everywhere (fullscreen mode)
- `Esc Esc` (with text in the prompt, nothing running) · `Ctrl+C` (nothing running): clear input; `Up` to recover
- `Ctrl+G` · `Ctrl+X Ctrl+E`: edit prompt in `$EDITOR`

## While Claude works

### Act on the running turn

- `Esc` · `Ctrl+C`: interrupt Claude
- `Ctrl+B` · `Ctrl+X Ctrl+B`: background running tasks
- `Ctrl+X Enter`: queue the message; it waits its turn and never interrupts
- `Ctrl+Enter` · `Ctrl+X Ctrl+S`: send queued messages now; running tasks move to the background
- `Up` (with messages queued): take them back into the prompt, to edit or drop
- `ultrathink` (typed while Claude works): raise the rest of the running turn to xhigh effort
- `/btw [question]` ⚡: ask a side question without adding to the conversation. With no argument, opens previous answers (`f` in an answer continues it in a forked subagent)

### See what it is doing

Mods draw in a band above the prompt and in panes; a built-in mod draws the diff panel, and another, easel, draws a chart when you ask for one (Pro, Max, Team or Enterprise; macOS and Linux).

- `/diff`: interactive diff viewer for uncommitted changes; in fullscreen, a live panel beside the conversation
- `Ctrl+X B` (in the diff panel): cycle what it compares against: session, uncommitted, branch
- `Ctrl+↑`/`Ctrl+↓` · `Alt+↑`/`Alt+↓` (in the diff panel): scroll its file list
- `/focus`: focus view: last prompt + tool summary + response (fullscreen mode, persists via `viewMode`)
- `Ctrl+O`: toggle the verbose transcript
- `/` (in the verbose transcript): search the conversation; `n`/`N` jump between matches (fullscreen mode)
- `v` (in the verbose transcript): open the conversation in `$VISUAL` or `$EDITOR` (fullscreen mode)
- `[` (in the verbose transcript): write the conversation to the terminal's scrollback, to search it there (fullscreen mode)
- `Tab` (on Yes or No in a permission prompt): add a comment to your answer
- `Ctrl+T`: toggle Claude's to-do checklist in background sessions and on older models; also in cloud sessions, and anywhere with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`
- `Ctrl+L` · `Cmd+K`: redraw the screen
- `PgUp`/`PgDn`: scroll the conversation (fullscreen mode)
- `Ctrl+Home`/`Ctrl+End`: jump to the conversation's start or end (fullscreen mode)
- `Shift+Left` (on an empty prompt): show a cursor in the conversation: arrows move it, `Shift`+arrows select text, `Ctrl+Shift+C` · `Cmd+C` copy (fullscreen mode)
- `Ctrl+]` (at that cursor): open the link under it (fullscreen mode)
- `Ctrl+X Tab`: move focus to the band, then each pane, then the prompt
- `Ctrl+X Ctrl+A`: collapse or expand the band
- `Ctrl+X ←` · `Ctrl+X ↑` (in a pane): grow the pane
- `Ctrl+X →` · `Ctrl+X ↓` (in a pane): shrink the pane
- `Ctrl+X X` (in a pane): close the pane

## Check the work

### Review the change

A local `/code-review` follows the review-only rules in `REVIEW.md`: the root one as it is on the default branch, and for a committed change, those in the folders above it.

- `/code-review [effort-level] [--fix] [--comment] [--include-nits] [--include-pre-existing] [--max-findings n|all|default] [pr#|branch|path]` · `/review` · `/ship:review` ⚡: review the branch's changes, or a PR/branch/path, for bugs and CLAUDE.md violations. Runs as a background subagent. `--fix` applies findings, `--comment` posts them on the PR. With no effort level it reuses the last one you typed. `--max-findings` reports more or fewer findings than the usual limit, and is reused until you pass `default`. Below max effort it hides minor findings and bugs that predate the change; `--include-nits` and `--include-pre-existing` show them
- `/code-review --stack` ⚡: review a branch and the branches it is stacked on in one run, findings grouped by branch; with `--comment`, each goes to its own branch's PR
- `/code-review ultra` · `/ultrareview` · `ultrareview` ☁️: deeper review, multi-agent cloud run (usage credits). `--post` preselects posting the findings to a github.com PR
- `/simplify [target]` ⚡: simplify the code (runs 4 parallel agents: reuse, simplify, efficiency, abstraction level)
- `/security-review` ⚡: review the local changes for injection / auth / data-exposure risks
- `/eval-builder [question]` ⚡: test `/code-review` on your repository's past bugs and tune `REVIEW.md` from the results; also tests a Claude Approvals classifier (beta, Claude subscription, needs feature-flag fetching)

### Run it

- `/run` ⚡: launch and drive the project to see a change working
- `/verify` (no project `verify` skill) ⚡: run the project e2e and verify its behavior; then save what worked as a project `verify` skill. Runs only when you call it
- `/verify` (with a project `verify` skill) ⚡: verify by following the saved recipe. Claude also runs it before committing code changes
- `/claude-in-chrome [task]` ⚡: carry out a task in your browser — test a web app, read console logs, fill forms, extract data

### Ship it

- `/ship [effort-level] [pr] [+bot]` ⚡: commit, push, open a GitHub PR if there is none, and review it; then watch the PR in this session for up to 7 days, pushing fixes for review feedback and failing checks. Effort defaults to `high`, `+bot` also reads that bot's comments, `/ship stop` ends the watch
- `/steward [pr] [+bot]` · `/ship:steward` ⚡: watch your open GitHub PR and push fixes, without `/ship`'s review; it acts on review feedback and failing checks in this session for up to 7 days. `/steward stop` ends the watch
- `/autofix-pr [prompt]` ⚡ ☁️: watch a PR, push fixes when CI fails

## Manage the conversation

- `/context [all]`: visualize context usage
- `/compact [instructions]` ⚡: summarize conversation to free context
- `/autocompact [auto|<tokens>]`: how full context gets before auto-compaction kicks in (e.g. `500k`); saved per model
- `/clear [name]` · `/reset` · `/new`: start fresh (also starts a new session)
- `/branch [name]`: branch the conversation: you switch to a new session; `/resume` returns to the original
- `Esc Esc` (on an empty prompt, nothing running) · `/rewind` · `/checkpoint` · `/undo`: rewind the conversation/code to a previous point, or summarize from or up to it
- `/copy [N]`: copy Nth-latest response (pick code blocks or quoted text interactively)
- `/export [filename]`: export conversation as plain text

## Manage sessions

### Start from the shell

- `claude "<request>"` ⚡: start a session with a first request
- `claude -c`: continue the most recent conversation in this directory
- `claude -r [session]`: resume a session by ID or name
- `claude --from-pr [pr]`: resume a session linked to a PR, by number or URL
- `claude --teleport [session]`: copy a cloud session into the terminal, with its branch; run it in a checkout of the same repository
- `claude -w [name]`: start in a new git worktree; `#<number>` or a PR URL starts from that PR
- `claude -p "<request>"` ⚡: print the response and exit
- `claude --bg "<request>"` ⚡: start a session in the background, freeing the terminal; prints its ID
- `claude --cloud "<task>"` ⚡ ☁️: create a cloud session for a task
- `claude --safe-mode`: start with all customizations off, to troubleshoot a broken setup
- `claude agents`: open agent view (your background sessions)

### Recognize this one

- `/recap` ⚡: one-line summary of the session
- `/rename [name]`: rename current session
- `/color [color|default]`: set the prompt bar color for this session; red, blue, green, yellow, purple, orange, pink or cyan, `default` resets it, none picks one at random; syncs to claude.ai, handy for telling concurrent sessions apart

### Pick up another

- `/resume [ended-session]` · `/continue`: switch to a past conversation; the current one is saved and can be resumed later. `Space` in the picker previews one without switching
- `/resume [background-session]` · `/continue`: attach to a running background session, backgrounding the current one
- `/teleport` · `/tp`: copy a claude.ai web session into the terminal (not synced)

### Move or mirror this one

Background sessions keep working after you close the terminal.
From the shell, `claude attach <id|name>` reattaches to one; `claude --help` also lists `logs`, `stop`, `respawn`, `rm`.

- `←` (on an empty prompt): background or detach the session, then open agent view (your background sessions)
- `/background [prompt]` · `/bg` ⚡: detach this session to run as a background agent, freeing the terminal
- `/desktop` · `/app`: continue in the desktop app
- `/remote-control [message|off]` · `/rc`: expose this local session to claude.ai; it runs here, mirrored both ways. A message turns it on and sends that message to Claude; `off` turns it off

### End it

- `Ctrl+C` (twice, nothing running) · `Ctrl+D` (twice, on an empty prompt) · `/exit` · `/quit`: exit CLI (or detach from a background session)
- `/stop`: stop the current background session (keeps the worktree)
- `Ctrl+Z`: suspend Claude Code to your shell; `fg` resumes it (Unix)

## Delegate & automate

### Hand a task to a copy of this conversation

- `/subtask <task>` ⚡: forked subagent — inherits the full conversation, runs in the background, returns its result *here*
- `/fork [prompt]` ⚡: copy the conversation into a new background session and keep working here; the copy edits in its own worktree

### Run agents in parallel

- `ultracode` ⚡: run a single task as a dynamic workflow
- `/batch <instruction>` ⚡: split a codebase-wide change into 5–30 units; once you approve the plan, one subagent + worktree per unit
- `/deep-research <question>` ⚡: fan out web searches, cross-check sources, synthesize a cited report

### Keep Claude working unattended

- `/goal [condition|clear]` ⚡: keep working until a condition is met. With no argument, shows the current goal
- `/loop [interval] [prompt]` · `/proactive` ⚡: run a prompt on an interval (or self-paced); with no prompt it runs an autonomous check, or `.claude/loop.md`
- `/schedule [description]` · `/routines` ⚡ ☁️: cloud scheduled tasks: a cloud agent that starts on a cron schedule or once at a set time
- `/big-bets [area or idea]` ⚡ ☁️: find the work that could make or save you the most money; a cloud session works for about an hour and publishes the results as an Artifact (rolling out, Max/Ultra/Team/Enterprise)

### See what is running, and control it

- `/tasks` · `/bashes`: view everything running in the background, and finished subagents; reopen one to message it, `t` teleports into a cloud session. Also lists scheduled tasks, `/loop` wakeups, the goal and forks, and each subagent's model and effort level
- `Ctrl+X Ctrl+K` (twice): stop all background subagents; also turns off artifact auto-replies for the rest of the session
- `/workflows`: workflow progress view (`r` restarts an agent, `s` saves the run as a command)
- `/list-agents` · `/peers`: list names for everything Claude can message (subagents, teammates, other sessions)

## Artifacts

- `/artifacts`: list your own and shared Artifacts; then attach one to the session, open it in the browser, or copy its link
- `Ctrl+]`: reopen the last Artifact
- `/design [brief]` ⚡ ☁️: draft a canvas of editable UI artboards, published as an Artifact; tweak one by hand, then tell Claude which to implement (research preview, Pro/Max/Team/Enterprise)
- `/slides [brief]` ⚡ ☁️: turn a brief into a slide deck, published as an Artifact; you edit and present it in the browser
- `/whiteboard [brief]` ⚡ ☁️: turn a brief into a whiteboard, published as an Artifact (when your organization has the Whiteboards template on)
- `/motion [brief]` ⚡ ☁️: turn a brief into an animation, published as an Artifact (Desktop app and cloud sessions, Team/Enterprise)

## Specialist skills

### Reference

Claude loads these on its own when needed; type one to load it up front.

- `/dataviz [request]` ⚡: chart / dashboard design guidance
- `/workflow-authoring` ⚡: the dynamic-workflow script reference — API, resume behavior, quality patterns
- `/plugin-authoring` ⚡: reference for writing a mod: a plugin that adds panes, commands and tool-call rules
- `/artifact-diagramming` ⚡: diagramming guidance for artifacts — when a diagram helps, and inline SVG that reads in light and dark themes
- `/artifact-capabilities` ⚡: what a published artifact can do at runtime: call your connectors, offer a file download; also which of those your account has

### Claude API projects

- `/claude-api` ⚡: load Claude API / Managed Agents docs for your project's language; also loads on its own when your code imports `anthropic`
- `/claude-api migrate` ⚡: move existing API code to a newer model
- `/claude-api upgrade` ⚡: take the SDK across a major version (Python `anthropic` 0.x to 1.x)
- `/claude-api api-version` ⚡: move Claude API code to the newest API version
- `/claude-api managed-agents-onboard` ⚡: walk through creating a Managed Agent
- `/claude-api managed-agents-onboard <url>` ⚡: set up the Managed Agents pattern a page describes, as `ant apply` files
- `/claude-api managed-agents-onboard <quickstart-name>` ⚡: build a Console quickstart template, such as `deep-researcher`, with the `ant` CLI
- `/claude-api managed-agents-secure` ⚡: compare a Managed Agent's settings with Anthropic's security guide, without changing anything
- `/claude-api prompt-audit` ⚡: flag instructions written for older models in prompts, skills and tool descriptions
- `/claude-api harness-audit` ⚡: flag agent harness code written for older models; proposes fixes as a diff, for loop limits, subagents and context management
- `/claude-api cost-optimize` ⚡: profile API spend and cut it one measured change at a time
- `/claude-api latency-optimize` ⚡: find where your API code makes people wait, and try faster settings against your eval
- `/claude-api build-eval` ⚡: build an eval set for your Claude-powered app
- `/claude-api hillclimb` ⚡: improve the app step by step against an existing eval
- `/claude-api preserved-thinking-migration` ⚡: find edits that drop preserved thinking, and fix them one at a time; covers edits to earlier turns, system prompt or tools

## Project setup

`CLAUDE.md` is read at launch from the working directory and every directory above it, plus `~/.claude/CLAUDE.md`; a subdirectory's loads when Claude reads a file there.
`AGENTS.md` is read the same way, but only when no `CLAUDE.md` exists in the working directory or above; Project instructions in `/config` can make Claude read both.
`CLAUDE.local.md` loads beside each `CLAUDE.md`, for your own notes on a project; keep it out of git.
Rules in `.claude/rules/` and `~/.claude/rules/` load like `CLAUDE.md`; a rule with `paths` loads only when Claude works on matching files.
`REVIEW.md` holds rules for `/code-review` alone; see it under [Check the work](#check-the-work).

- `/init` ⚡: generate CLAUDE.md for a project
- `/memory`: edit CLAUDE.md / rules files, toggle auto-memory (project-scoped)
- `/run-skill-generator` ⚡: teach `/run` and `/verify` how to build, launch and drive this project
- `/claude-approvals [request]` ⚡: edit, explain or tune your Claude Approvals policy file or classifier; the policy sets who must approve each path of a GitHub PR (needs feature-flag fetching)
- `/design-sync [hint]` ⚡: publish your repository's React design system to claude.ai as a Design System artifact
- `/team-onboarding` ⚡: onboarding guide for teammates

## Inspect & diagnose

- `/usage` · `/cost` · `/stats`: session cost and plan limits; also breakdowns per skill, agent and `/loop`, plus prompt-cache hit ratio. `f` applies the fixes its warnings name
- `/project [id|address|clear] [--save]`: set the claude.ai Project for this session's usage reports; `--save` keeps it for later sessions in the same folder. With no argument, shows the current one (Enterprise, needs feature-flag fetching)
- `/tags [tag=value ...|clear]`: choose up to five of your admin's tags for this session's usage reports (Enterprise, needs feature-flag fetching)
- `/status`: version, model, account, connectivity; also session kind, GitHub connection for cloud sessions, and setup problems in agent, skill and command files, keybindings and hook matchers
- `/doctor` · `/checkup` ⚡: setup checkup that proposes fixes; issues include unused skills/MCP/plugins, redundant `CLAUDE.md` content and slow hooks
- `/doctor prompt-audit [path]` ⚡: audit your instructions for prompting written for older models; covers CLAUDE.md files, skills, agents, commands and saved memories, and finds writing-style rules that make Claude's writing worse
- `/skill-doctor`: which of your loaded skills go unused and what each costs in context, so you can prune them (needs feature-flag fetching)
- `/notifications`: list this session's notifications, such as an expiring login or an MCP server that needs sign-in (rolling out)
- `/debug [description]` ⚡: enable debug logging and troubleshoot
- `/heapdump`: heap snapshot for memory diagnosis
- `/feedback [report]` · `/bug` · `/share`: send product feedback about Claude Code

## Configure

What you set here is persistent between sessions.

### Settings

- `/config [key=value ...]` · `/settings`: theme, model default, output style, etc.
- `/update-config [request]` ⚡: edit `settings.json` in free language ("allow npm test", "add a hook that…")

### Permissions

- `/permissions` · `/allowed-tools`: manage allow, ask and deny rules for tool permissions
- `/fewer-permission-prompts` ⚡: scan transcripts, add a read-only allowlist to project settings
- `/auto-mode-setup` ⚡: draft `autoMode.environment` entries from your project and recent sessions; review, then save them to user settings
- `/sandbox`: set up sandbox mode; saved for this project, in `.claude/settings.local.json`

### Extensions

Skills and plugins you enable on claude.ai also load in your terminal sessions.
MCP servers can provide skills too, listed in the `/` menu as `server:skill`.

- `/plugin [subcommand]`: manage plugins (list, install, enable, disable)
- `/plugin install <plugin>@<marketplace>`: install a marketplace plugin at user scope, without a confirmation step
- `/plugin install <git address>`: install a plugin from a git address and use it right away; takes `git@`, `https://` or `owner/repo`
- `/reload-plugins [--force]`: reload active plugins, when a change didn't take effect on its own
- `/skills`: list skills, toggle visibility
- `/reload-skills`: re-scan skill directories
- `/mcp [(reconnect|enable|disable) (<server>|all)]`: manage MCP server connections
- `/hooks`: view/edit hook configurations (user and project scope)

### Look & input

- `/statusline` ⚡: configure the status line (describe it, or auto-configure from your shell prompt)
- `/theme`: color theme; `Ctrl+T` in the picker toggles syntax highlighting in code blocks
- `/tui [classic|fullscreen]`: switch renderer; relaunches with the conversation intact. With no argument, prints the active one
- `/scroll-speed`: mouse wheel speed (fullscreen mode)
- `/keybindings`: open keyboard shortcuts file
- `/voice [hold|tap|off]`: voice dictation with `Space`. With no argument, toggles it

### Account & plan

- `/login` / `/logout`: Anthropic account sign in/out
- `/upgrade`: switch to higher plan tier
- `/usage-credits`: configure usage credits for when you hit a limit
- `/rate-limit-options`: what to do when a usage limit blocks you — auto-continue at reset, add credits, upgrade
- `/privacy-settings`: view/update privacy settings
- `/access`: view the verification programs your account is in, such as the Cyber Verification Program (Claude subscription)

### One-time integrations

- `/import [codex|gemini|cursor] [--dry-run] [--yes]`: bring configuration over from Codex / Gemini CLI / Cursor: instruction files, MCP servers, commands, subagents and skills
- `/terminal-setup`: terminal keybindings
- `/ide`: IDE integrations and status
- `/chrome`: Claude in Chrome settings
- `/mobile` · `/ios` · `/android`: QR code to download the mobile app
- `/web-setup`: connect GitHub for Claude Code on the web
- `/remote-env`: default environment for cloud agents
- `/install-github-app`: Claude GitHub App for a repo
- `/install-slack-app`: Claude Slack app
- `/setup-bedrock`: Amazon Bedrock auth
- `/setup-vertex`: Google Cloud auth

## Updates

- `/changelog` · `/release-notes`: browse and search the release notes for each version; shows what's new since your last update
- `/restart` · `/update`: restart Claude Code to apply an installed update; this session resumes (Pro, Max or Ultra plan; native install on macOS or Linux)

## Learn

- `?` (on an empty prompt): toggle the shortcut help panel
- `/help`: help and available commands
- `/powerup`: interactive lessons
- `/insights` ⚡: cross-session report across all projects: project areas, interaction patterns, friction points, prompts auto mode could have spared you

## Extras

- `/radio`: Claude FM lo-fi radio
- `/buddy`: hatch or pick a virtual pet that sits beside the message box, through January 3 (Pro, Max or Ultra; fullscreen mode)
- `/stickers`: check Claude Code sticker availability; for now they are all claimed
- `/passes`: share a free week with friends

______________________________________________________________________

## What ultracode does

`ultracode` opts into *dynamic workflows*: instead of working turn by turn, Claude writes a JavaScript orchestration script and a runtime executes it in the background.
It spawns many subagents (16 concurrent by default, 1000 per run max) while the session stays responsive.
Intermediate results stay in script variables, only the final answer lands in context.

- Keyword form (`ultracode` in a message): run one task as a workflow. Plain "use a workflow" works too.
- Session form (`/effort ultracode`, or `Tab` in the `/effort` slider): Claude plans a workflow for every substantive task, possibly several per request (understand, change, verify). More tokens and slower per request.
- Skill form (workflows like `/deep-research`): some bundled skills already are workflows, so they fan out without you opting in.
- Watch and manage with `/workflows`; `/workflow-authoring` loads the script-API reference before you hand-edit a saved script.
- Size: Claude aims for under 10 agents per run (medium), or under 5 on Pro plans (small); change it with Dynamic workflow size in `/config`.
- Cost: a run can spend far more than the same task in conversation. Gauge on a small slice first, and check `/model` before a large run, agents inherit the session model.
- Usage limit: a run that hits it pauses and resumes at reset.
- Permissions: subagents use the session's permission mode and your permission rules.

## Beyond slash commands

Other parts of Claude Code worth knowing:

- the `claude` CLI (flags and subcommands): <https://code.claude.com/docs/en/cli-reference>
- permission rules (wildcards, `domain:` and MCP forms, what is auto-allowed): <https://code.claude.com/docs/en/permissions>
- hooks: recipes in <https://code.claude.com/docs/en/hooks-guide>, all the events in <https://code.claude.com/docs/en/hooks>
- environment variables: <https://code.claude.com/docs/en/env-vars>

<!-- Deliberately not listed:
/agents  - since v2.1.198 it only prints "ask Claude, or edit .claude/agents/", and
   since 2.1.281 it is gone from the / menu and /help; typing it still explains
/ultraplan, /pr-comments, /vim  - removed upstream, the docs table keeps tombstone rows

Registered as bundled skills at 2.1.332, but only a Cowork session can type them:
/explain-usage, /setup-claude (alias /setup-cowork)  - isEnabled demands the
   remote_cowork entrypoint
Re-check by grepping the binary for userInvocable:!0 near isEnabled; the name beside
them may be a minified variable, so search for the quoted name too.

Not out yet at 2.1.332 - re-check at each refresh; they go in the sheet when they ship:
/commit, /pr  - bundled skills gated on the tengu_cinder_relay flag, off by default
/brief, Ctrl+Shift+B  - brief mode: the command needs enable_slash_command in the
   tengu_kairos_brief_config flag, off by default
/send-to-project  - send the session to a Claude Project; only the user can run it. In
   the / menu of some accounts, behind the tengu_amber_tributary_dotterel flag, off by
   default; the docs say Projects are not in the terminal CLI

/artifact-design, /keybindings-help  - bundled skills registered userInvocable:!1
   at 2.1.286: reference for Claude to load, absent from the docs table and from
   the / menu until the full name is typed. Ask in plain words instead.

This file has no changelog section - the git history is the changelog.
Line 4 always names the version the file reflects, so git log alone answers
which releases have been read.
  git log --oneline                 what versions are covered
  git show <commit>                 the notes for one version
  git log -p -- claude-commands.md  when a line last changed, and why
-->
