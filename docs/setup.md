# Setup

## Claude Code

Start every session in this repo. Claude Code reads `.claude/settings.json` as project settings, so the plugins and output style load only here. Keep `~/.claude/settings.json` a plain file for settings that belong to one machine. Install the plugin at project scope:

```bash
claude plugin install mattpocock-skills@mattpocock --scope project
```

## Codex

The ChatGPT app owns `~/.codex/config.toml`. Install the plugins with:

```bash
codex plugin marketplace add mattpocock/skills && codex plugin add mattpocock-skills@mattpocock
```

If `codex` is not found, link the CLI bundled in the ChatGPT app:

```bash
ln -sf /Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex ~/.local/bin/codex
```

## Updating plugins

Matt Pocock's plugin often changes without a version bump, so `update` reports it as current. Reinstall to get the latest commit:

```bash
claude plugin uninstall mattpocock-skills@mattpocock --scope project && claude plugin install mattpocock-skills@mattpocock --scope project
codex plugin remove mattpocock-skills@mattpocock && codex plugin add mattpocock-skills@mattpocock
```
