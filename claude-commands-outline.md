# Claude Code Commands and Shortcuts: Outline

Every command and key in [the cheatsheet](claude-commands.md), by section and group.
Generated from it by `tools/outline.py`; edit the sheet, not this file.

## [Set how Claude runs](claude-commands.md#set-how-claude-runs)

- **Set at the start:** `/model`, `/fast`, `Alt+T`
- **Change any time:** `/effort`, `Shift+Up` / `Shift+Down`, `/effort ultracode`, `/advisor`, `/output-style`
- **What Claude may do, and where:** `Shift+Tab`, `/plan`, `/plan <task>`, `/cd`, `/add-dir`, `Ctrl+X Y`, `Ctrl+X O`, `Ctrl+X D`

## [Write the prompt](claude-commands.md#write-the-prompt)

- **In the message:** `@file` / `@dir` / `@server:resource`, `@session-name`, `!<cmd>`, `/skill-a /skill-b`, `ultrathink`, `:name:`
- **Editing:** `Shift+Enter`, `Tab` (with a suggestion showing), `Tab` (after a `/` typed mid-prompt), `Space`, `Ctrl+Shift+-`, `Ctrl+V`, `Ctrl+S`, `Up` / `Down`, `Ctrl+R`, `Esc Esc` (with text in the prompt, nothing running), `Ctrl+G`

## [While Claude works](claude-commands.md#while-claude-works)

- **Act on the running turn:** `Esc`, `Ctrl+B`, `Ctrl+X Enter`, `Ctrl+Enter`, `Up`, `ultrathink` (typed while Claude works), `/btw`
- **See what it is doing:** `/diff`, `Ctrl+X B`, `Ctrl+↑` / `Ctrl+↓`, `/focus`, `Ctrl+O`, `/`, `v`, `[`, `Tab` (on Yes or No in a permission prompt), `Ctrl+T`, `Ctrl+L`, `PgUp` / `PgDn`, `Ctrl+Home` / `Ctrl+End`, `Shift+Left`, `Ctrl+]` (at that cursor), `Ctrl+X Tab`, `Ctrl+X Ctrl+A`, `Ctrl+X ←`, `Ctrl+X →`, `Ctrl+X X`

## [Check the work](claude-commands.md#check-the-work)

- **Review the change:** `/code-review`, `/code-review --stack`, `/code-review ultra`, `/simplify`, `/security-review`, `/eval-builder`
- **Run it:** `/run`, `/verify` (no project `verify` skill), `/verify` (with a project `verify` skill), `/claude-in-chrome`
- **Ship it:** `/ship`, `/steward`, `/autofix-pr`

## [Manage the conversation](claude-commands.md#manage-the-conversation)

- `/context`, `/compact`, `/autocompact`, `/clear`, `/branch`, `Esc Esc` (on an empty prompt, nothing running) · `/rewind`, `/copy`, `/export`

## [Manage sessions](claude-commands.md#manage-sessions)

- **Start from the shell:** `claude "<request>"`, `claude -c`, `claude -r`, `claude --from-pr`, `claude --teleport`, `claude -w`, `claude -p "<request>"`, `claude --bg "<request>"`, `claude --cloud "<task>"`, `claude --safe-mode`, `claude agents`
- **Recognize this one:** `/recap`, `/rename`, `/color`
- **Pick up another:** `/resume [ended-session]`, `/resume [background-session]`, `/teleport`
- **Move or mirror this one:** `←`, `/background`, `/desktop`, `/remote-control`
- **End it:** `Ctrl+C` · `/exit`, `/stop`, `Ctrl+Z`

## [Delegate & automate](claude-commands.md#delegate--automate)

- **Hand a task to a copy of this conversation:** `/subtask`, `/fork`
- **Run agents in parallel:** `ultracode`, `/batch`, `/deep-research`
- **Keep Claude working unattended:** `/goal`, `/loop`, `/schedule`, `/big-bets`
- **See what is running, and control it:** `/tasks`, `Ctrl+X Ctrl+K`, `/workflows`, `/list-agents`

## [Artifacts](claude-commands.md#artifacts)

- `/artifacts`, `Ctrl+]`, `/design`, `/slides`, `/whiteboard`, `/motion`

## [Specialist skills](claude-commands.md#specialist-skills)

- **Reference:** `/dataviz`, `/workflow-authoring`, `/plugin-authoring`, `/artifact-diagramming`, `/artifact-capabilities`
- **Claude API projects:** `/claude-api`, `/claude-api migrate`, `/claude-api upgrade`, `/claude-api api-version`, `/claude-api managed-agents-onboard`, `/claude-api managed-agents-onboard <url>`, `/claude-api managed-agents-onboard <quickstart-name>`, `/claude-api managed-agents-secure`, `/claude-api prompt-audit`, `/claude-api harness-audit`, `/claude-api cost-optimize`, `/claude-api latency-optimize`, `/claude-api build-eval`, `/claude-api hillclimb`, `/claude-api preserved-thinking-migration`

## [Project setup](claude-commands.md#project-setup)

- `/init`, `/memory`, `/run-skill-generator`, `/claude-approvals`, `/design-sync`, `/team-onboarding`

## [Inspect & diagnose](claude-commands.md#inspect--diagnose)

- `/usage`, `/project`, `/tags`, `/status`, `/doctor`, `/doctor prompt-audit`, `/skill-doctor`, `/notifications`, `/debug`, `/heapdump`, `/feedback`

## [Configure](claude-commands.md#configure)

- **Settings:** `/config`, `/update-config`
- **Permissions:** `/permissions`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/sandbox`
- **Extensions:** `/plugin`, `/plugin install <plugin>@<marketplace>`, `/plugin install <git address>`, `/reload-plugins`, `/skills`, `/reload-skills`, `/mcp`, `/hooks`
- **Look & input:** `/statusline`, `/theme`, `/tui`, `/scroll-speed`, `/keybindings`, `/voice`
- **Account & plan:** `/login` / `/logout`, `/upgrade`, `/usage-credits`, `/rate-limit-options`, `/privacy-settings`, `/access`
- **One-time integrations:** `/import`, `/terminal-setup`, `/ide`, `/chrome`, `/mobile`, `/web-setup`, `/remote-env`, `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex`

## [Updates](claude-commands.md#updates)

- `/changelog`, `/restart`

## [Learn](claude-commands.md#learn)

- `?`, `/help`, `/powerup`, `/insights`

## [Extras](claude-commands.md#extras)

- `/radio`, `/buddy`, `/stickers`, `/passes`
