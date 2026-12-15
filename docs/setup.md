# Setup

## Claude Code

`~/.claude/settings.json` is a symlink to `.claude/settings.json` in this repo:

```bash
ln -sf ~/Documents/GitHub/personal-wiki/.claude/settings.json ~/.claude/settings.json
```

## Codex

The ChatGPT app owns `~/.codex/config.toml`. Install the plugins with:

```bash
codex plugin marketplace add mattpocock/skills && codex plugin add mattpocock-skills@mattpocock
codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail
```

If `codex` is not found, link the CLI bundled in the ChatGPT app:

```bash
ln -sf /Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex ~/.local/bin/codex
```

## Updating plugins

Matt Pocock's plugin often changes without a version bump, so `update` reports it as current. Reinstall to get the latest commit:

```bash
claude plugin uninstall mattpocock-skills@mattpocock && claude plugin install mattpocock-skills@mattpocock
codex plugin remove mattpocock-skills@mattpocock && codex plugin add mattpocock-skills@mattpocock
```
