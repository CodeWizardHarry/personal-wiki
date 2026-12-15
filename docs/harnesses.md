# Harnesses

Which file each agent harness reads for each kind of setup. Paths starting with `~` are outside this repo. Install steps are in `setup.md`. Sources and test results are in `research/`.

| | Claude Code | Codex | Copilot CLI | Copilot in VS Code | Grok Build |
|---|---|---|---|---|---|
| Instructions | `CLAUDE.md`, which imports `AGENTS.md` | `AGENTS.md` | `AGENTS.md`, `.github/copilot-instructions.md` | `AGENTS.md`, `.github/copilot-instructions.md`. No setting is documented for the Copilot harness. The deprecated Local harness needs `chat.useAgentsMdFile`. | `AGENTS.md`, `CLAUDE.md`, and `*.md` files in `.grok/rules/` and `.claude/rules/` |
| Skills | `.claude/skills/` | `.agents/skills/`, a symlink to `.claude/skills/` | `.github/skills/`, `.agents/skills/`, `.claude/skills/` for this repo. `~/.copilot/skills/`, `~/.agents/skills/` for all projects. | `.github/skills/` for this repo, `~/.copilot/skills/` for all projects. The deprecated Local harness also reads `.claude/skills/` and `.agents/skills/`. | `.grok/skills/` for this repo, `~/.grok/skills/` and `~/.agents/skills/` for all projects. Also reads Claude Code skills, but the docs do not name the folder. |
| Plugins declared in | `.claude/settings.json`, as project settings | `~/.codex/config.toml`, written by `codex plugin add` | `enabledPlugins` in `.github/copilot/settings.json` for this repo, `~/.copilot/settings.json` for all projects. Also reads `enabledPlugins` from `.claude/settings.json`. | `enabledPlugins` in `.github/copilot/settings.json` for this repo. Needs the `chat.plugins.enabled` setting. The user-level file is not documented. | `[plugins] enabled` in `~/.grok/config.toml` or `.grok/config.toml`. Also reads Claude Code plugins. |
| Plugins installed to | `~/.claude/plugins/cache/` | `~/.codex/plugins/cache/` | `~/.copilot/installed-plugins/` | Not documented. It also finds plugins that Copilot CLI installed in `~/.copilot/installed-plugins/`. | `~/.grok/plugins/marketplaces/` for marketplace installs |
| MCP servers declared in | `.mcp.json` for this repo, `~/.claude.json` for all projects | `[mcp_servers]` in `~/.codex/config.toml` | `.mcp.json` or `.github/mcp.json` for this repo, `~/.copilot/mcp-config.json` for all projects | `.mcp.json` for this repo, `~/.copilot/mcp-config.json` for all projects. `.vscode/mcp.json` and the profile `mcp.json` belong to the deprecated Local harness. | `[mcp_servers]` in `.grok/config.toml` for this repo and `~/.grok/config.toml` for all projects. Also reads `.mcp.json` and `~/.claude.json`. |
| MCP files in this repo | None | None | None | None | None |
| Checked | Tested here | Tested here | Docs | Docs | Docs |

A plugin can also bring its own MCP servers and hooks, declared inside the plugin's folder.

## One source per kind

- Instructions: edit `AGENTS.md` only. `CLAUDE.md` stays the one line `@AGENTS.md`, because Codex and Copilot read `AGENTS.md` as plain text and do not follow the import.
- Skills: add them under `.claude/skills/<name>/SKILL.md` only. Codex does not read `.claude/skills/`, so it needs the `.agents/skills` symlink.
- Plugins: each harness keeps its own list. Adding a plugin means editing `.claude/settings.json`, `.github/copilot/settings.json`, and running `codex plugin add`.

## Known gaps

- On Windows, git may check out `.agents/skills` as a text file instead of a symlink. Claude Code and Copilot CLI still read `.claude/skills/`. Codex would lose the repo skills.
- The VS Code docs list only `.github/skills/` as the repo skills folder for the Copilot harness. This repo has no `.github/skills/`, so VS Code may not load the repo skills.
- Matt Pocock's plugin often changes without a version bump. Claude Code and Codex then report it as current, so reinstall it to update.
- A Copilot Business or Enterprise policy can turn off skills, plugins or agent mode.

## Sources

Checked on 2026-12-15. The docs.x.ai links now redirect to docs.grok.com.

- https://code.claude.com/docs/en/mcp
- https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing
- https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference
- https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference
- https://code.visualstudio.com/docs/copilot/customization/custom-instructions
- https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- https://code.visualstudio.com/docs/copilot/customization/agent-skills
- https://code.visualstudio.com/docs/agents/reference/agent-skills-reference
- https://code.visualstudio.com/docs/copilot/customization/agent-plugins
- https://code.visualstudio.com/docs/copilot/customization/mcp-servers
- https://code.visualstudio.com/docs/agents/reference/mcp-configuration
- https://docs.grok.com/build/features/project-rules.md
- https://docs.grok.com/build/features/skills-plugins-marketplaces.md
- https://docs.grok.com/build/features/mcp-servers.md
- https://docs.grok.com/build/settings/reference.md
