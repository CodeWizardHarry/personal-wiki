# personal-wiki

Harry's home repo. Run agents from here.
Project files (AGENTS.md or CLAUDE.md inside a repo) override this file where they disagree.

## How I work

1. Use Matt Pocock's skills.
2. Never write code comments.

## Codex setup

The ChatGPT app manages `~/.codex/config.toml`, so it is not kept in this repo. To reinstall the Codex plugins on a new machine:

```bash
codex plugin marketplace add mattpocock/skills && codex plugin add mattpocock-skills@mattpocock
codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail
```

## Other Repos

- harry-platform (Harry's side projects, one per `projects/<name>/`): ~/Documents/GitHub/harry-platform. Clone from https://github.com/CodeWizardHarry/harry-platform.git if missing. Read its AGENTS.md first, then the AGENTS.md of the one project you work on.
- files-sharing-system (PDF books plus VS Code settings and shortcuts; no code): ~/Documents/GitHub/files-sharing-system. Clone from https://github.com/CodeWizardHarry/files-sharing-system.git if missing.
