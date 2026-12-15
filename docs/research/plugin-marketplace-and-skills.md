# Local plugin marketplace vs plain skill folders (Claude Code and Codex)

Checked 2026-12-15 against Claude Code docs (code.claude.com), Codex docs (developers.openai.com, which redirects skills pages to learn.chatgpt.com), the `openai/codex` source on `main`, the local Codex CLI 0.177.1 `help` output, and the installed copies of `mattpocock-skills` 1.3.2.

## Verdicts

| # | Claim | Verdict | Correction |
|---|---|---|---|
| 1 | Claude Code supports a local-directory marketplace in `extraKnownMarketplaces` and `/plugin marketplace add <path>` | TRUE | Shape is `{"source": {"source": "directory", "path": "<marketplace root>"}}`. A `file` type also exists. |
| 2 | Codex supports a local-path marketplace via CLI and `[marketplaces.X] source_type = "local"` | TRUE | `codex plugin marketplace add <dir>` writes the config entry. The path must be a directory, and the TOML keys come from the source code, not the docs. |
| 3 | Both tools copy local-marketplace plugins into their cache and load from there | PARTLY | Codex: true. Claude Code: false. A relative-path plugin in a local-path marketplace loads in place from the source directory. |
| 4 | Edits to the repo copy need an update or reinstall in each tool | PARTLY | Claude Code picks up edits at the next session or after `/reload-plugins`. Codex needs a reinstall, because the pinned `"version": "1.3.2"` stops its startup refresh. |
| 5 | A local marketplace needs a manifest; does the repo ship one? | PARTLY | Yes, the repo already ships `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`, and both tools read them. Its marketplace name `mattpocock` clashes with the GitHub marketplace you have registered now. |
| 6 | Claude Code loads `~/.claude/skills/<name>/SKILL.md` and `<project>/.claude/skills/`, and symlinking `~/.claude/skills` works | PARTLY | The locations are right. The docs cover a symlink for each skill entry, not for the whole folder. The repo nests skills two levels deep (`skills/<category>/<name>`), so pointing the folder at `skills/` does not match the documented one-level layout. |
| 7 | Skills loaded this way lose the `mattpocock-skills:` prefix | PARTLY | True for plain Claude skills. It is false if the whole repo sits in `~/.claude/skills/` as a skills-directory plugin. In Codex the prefix may survive, because it takes the namespace from the nearest plugin manifest. |
| 8 | Codex has a user skills folder that can point at the same directory, and SKILL.md is compatible | PARTLY | The documented path is `~/.agents/skills`. `~/.codex/skills` still loads but is deprecated in the source. The format is compatible, but Codex scans 6 levels deep and Claude Code reads one, so the same folder behaves differently in each tool. |
| 9 | Skill edits under approach 1 apply next session or live, with no cache | TRUE | Both tools pick up edits live. The fallback is `/reload-skills` in Claude Code and a restart in Codex. |

## 1. Claude Code local-directory marketplace

TRUE.

- Marketplace source table: `directory` has the field `path`, `marketplace add` input "A path to a directory", and in `extraKnownMarketplaces` it "Loads". `file` takes a path to the `.json` file. Source: https://code.claude.com/docs/en/plugins/marketplace-reference.md#marketplace-sources
- The `path` field for `directory` is "The marketplace root, the directory that contains `.claude-plugin/marketplace.json`". (same page)
- The settings entry would look like `"extraKnownMarketplaces": {"<name>": {"source": {"source": "directory", "path": "/Users/keran/Documents/GitHub/personal-wiki/.claude/plugins/mattpocock-skills"}}}`. The key must match the `name` in the repo's `marketplace.json`, which is `mattpocock`.
- The CLI is `claude plugin marketplace add ./my-marketplace`, and in a session it is `/plugin marketplace add`. That command writes the source to `extraKnownMarketplaces` in user settings. Sources: https://code.claude.com/docs/en/plugins/create-marketplace.md and https://code.claude.com/docs/en/plugins/loading.md#check-which-stage-a-plugin-reached
- Caveats:
  - "Claude Code doesn't scan a project's `.claude/plugins/` directory" (loading.md). Putting the clone under `personal-wiki/.claude/plugins/` is fine only because you register it explicitly.
  - The validator warns "Local source ... is or traverses a symlink, so <path> was not read" (marketplace-reference.md, Validation messages). Use the real path, not a symlink.
  - "Each user registers one marketplace per `name`" (marketplace-reference.md). The repo's marketplace is named `mattpocock`, the same name as the registered GitHub source in `/Users/keran/Documents/GitHub/personal-wiki/.claude/settings.json`. Remove the GitHub marketplace before adding the local one.

## 2. Codex local-path marketplace

TRUE.

- `codex help plugin marketplace add` (CLI 0.177.1) prints "a local path, owner/repo[@ref], HTTPS Git URL, or SSH Git URL", with the example `codex plugin marketplace add ./path/to/marketplace`.
- Docs: "Use `codex plugin marketplace add` to add and track a marketplace source". Source: https://developers.openai.com/codex/plugins/build ("Add a marketplace from the CLI"). The docs do not show the TOML keys.
- Source code:
  - `codex-rs/config/src/types.rs`: `enum MarketplaceSourceType { Git, Local }`, serialized in snake_case.
  - `codex-rs/core-plugins/src/installed_marketplaces.rs`: for `source_type == "local"`, the marketplace root is the `source` string.
  - `codex-rs/core-plugins/src/marketplace_add/source.rs`: a file path is rejected with "local marketplace source must be a directory, not a file". The path is canonicalized.
- Local evidence: `/Users/keran/Documents/GitHub/personal-wiki/.codex/config.toml` already contains two `source_type = "local"` entries (`openai-bundled`, `openai-primary-runtime`), each with an absolute `source` path.

## 3. Copy into cache vs load in place

PARTLY. The tools behave differently.

Claude Code does not copy this case. From https://code.claude.com/docs/en/plugins/loading.md#in-place-and-copied-plugins:

- "Relative-path plugins in a marketplace you added from a local path": "the plugin loads in place from its path inside the marketplace folder".
- Every other marketplace plugin is copied into `cache/<marketplace>/<plugin>/<version>/`.
- "A marketplace added from a local `file` or `directory` source has no copy" under `marketplaces/` (Find plugins on disk).
- The repo's entry is `"source": "./"`, which is a relative path, so it would load in place.

Codex copies. From https://developers.openai.com/codex/plugins/build ("How local marketplaces work"):

- Plugins install into `~/.codex/plugins/cache/$MARKETPLACE_NAME/$PLUGIN_NAME/$VERSION/`.
- Codex "loads the installed copy from that cache path rather than directly from the marketplace entry."
- Source: `codex-rs/plugin-materialization/src/store.rs` runs `copy_dir_recursive(source, &staged_version_root)` and then swaps the result in atomically. That copy handles only directories and regular files, so symlinks in the source are silently dropped.
- Version directory: the docs say `$VERSION` is `local` for local plugins. The source takes `plugin.json`'s `version` first and falls back to `DEFAULT_PLUGIN_VERSION` (`plugin_version_for_install_manifest`). For this repo that gives `.../mattpocock-skills/1.3.2/`, which matches the cache you have now.

## 4. Do edits need a reinstall? Are there in-place modes?

PARTLY.

Claude Code:

- With a local-directory marketplace, no reinstall is needed. "Your edits to the source directory take effect at the next session start or `/reload-plugins`, and you don't need to increase the version." (loading.md, In-place and copied plugins)
- Other modes that load in place:
  - `--plugin-dir <path>` and `CLAUDE_CODE_PLUGIN_DIRS` load a plugin for one session (https://code.claude.com/docs/en/plugins/create.md#develop-without-a-marketplace).
  - A folder under `~/.claude/skills/` that contains `.claude-plugin/plugin.json` loads every session as `<name>@skills-dir` with "no flag and no install step" (create.md, Make a plugin load in every session).
  - loading.md: "`--plugin-dir` and skills-directory plugins: on your machine, the directory loads in place".

Codex:

- Edits need a reinstall.
- Docs: after changing the plugin directory, "restart the ChatGPT desktop app so the local install picks up the new files" (plugins/build).
- The source shows that a restart alone does not pick up edits for this repo:
  - `codex-rs/core-plugins/src/manager.rs`: the startup refresh runs `NonCuratedCacheRefreshMode::IfVersionChanged`.
  - `codex-rs/core-plugins/src/loader.rs`: if the active cached version equals the source's version, the refresh returns without reinstalling.
  - The repo's `plugin.json` pins `"version": "1.3.2"`, so edits never trigger a refresh.
  - `ForceReinstall` runs only after `codex plugin marketplace upgrade`, which the CLI help says refreshes Git marketplace snapshots only.
- Ways to apply edits:
  - Run `codex plugin remove mattpocock-skills@<mp>`, then `codex plugin add mattpocock-skills@<mp>`. Re-running `add` alone probably also works: `install_plugin` goes through `replace_plugin_root_atomically`, which replaces an existing entry, and I found no "already installed" short-circuit. This was not tested.
  - Or bump `version`.
- I found no plugin mode in Codex that loads in place. Codex skill folders (claim 8) are read live.

## 5. Marketplace manifest

PARTLY. The repo already ships what both tools need.

Claude Code requires `.claude-plugin/marketplace.json` at the marketplace root. "Save the marketplace file at `.claude-plugin/marketplace.json`" (marketplace-reference.md, Marketplace file). The `file` source type allows a file kept somewhere else.

Codex looks for these files in order (`MARKETPLACE_MANIFEST_RELATIVE_PATHS` in `codex-rs/core-plugins/src/marketplace.rs`):

- `.agents/plugins/marketplace.json`
- `.agents/plugins/api_marketplace.json`
- `.claude-plugin/marketplace.json`
- `.cursor-plugin/marketplace.json`

The docs call the `.claude-plugin` file "a legacy-compatible marketplace" (plugins/build). A string source of `"./"` resolves to the marketplace root (`resolve_local_plugin_source_path`). Codex also accepts `.claude-plugin/plugin.json` as a manifest (`ALTERNATE_PLUGIN_MANIFEST_RELATIVE_PATH` in `codex-rs/plugin-materialization/src/manifest.rs`).

The repo ships both files:

- `.claude-plugin/marketplace.json` has `name: "mattpocock"` and one plugin, `mattpocock-skills`, with `source: "./"` and `version: "1.3.2"`.
- `.claude-plugin/plugin.json` lists 27 skill paths explicitly.
- The current Codex cache (`/Users/keran/.codex/plugins/cache/mattpocock/mattpocock-skills/1.3.2`) has no `.codex-plugin/`, which shows Codex installed it from the `.claude-plugin` files.

No new manifest is needed. The only conflict is the `mattpocock` name (see claim 1). Codex probably has the same one-name rule, because its config is keyed `[marketplaces.<name>]`.

## 6. Claude Code standalone skill locations and symlinks

PARTLY.

- Locations confirmed:
  - Personal: `~/.claude/skills/<skill-name>/SKILL.md`.
  - Project: `.claude/skills/<skill-name>/SKILL.md`.
  - Project skills also load from parent directories up to the repo root.
  - Source: https://code.claude.com/docs/en/skills
- Symlinks: "a `<skill-name>` entry in the enterprise, personal, or project location can be a symlink to a directory elsewhere on disk" (skills page). Each skill entry may be a symlink. The docs say nothing about `~/.claude/skills` itself being a symlink.
- Layout mismatch:
  - The repo keeps skills at `skills/<category>/<name>/SKILL.md`. All 40 SKILL.md files are two levels below `skills/`.
  - The docs describe only one level: `~/.claude/skills/<name>/SKILL.md`.
  - So symlinking `~/.claude/skills` to the repo's `skills/` does not match the documented layout. You would need one symlink per skill, or a flattened folder.
  - `skills/` also holds `in-progress/`, `misc/` and `deprecated/`, which `plugin.json` does not ship. That is 40 SKILL.md files against 27 in the plugin.
- `~/.claude/skills` is not empty now: it holds `learned/` and `synced/`. Replacing the folder with a symlink would hide them.
- A third option the docs support: put the whole repo at `~/.claude/skills/mattpocock-skills/`. It has `.claude-plugin/plugin.json`, so it would load in place as `mattpocock-skills@skills-dir`. An installed marketplace plugin with the same name takes precedence over it (loading.md, Name conflicts), so uninstall the marketplace copy first.

## 7. Namespace prefix

PARTLY.

Claude Code:

- Plain skills have no prefix: "plugin skills are namespaced as `/plugin-name:skill-name`" while standalone skills use the directory or frontmatter name (skills page).
- A skills-directory plugin keeps the prefix: "Skills you add under `skills/` inside the plugin get the plugin-name prefix" (create.md).

Codex:

- `codex-rs/ext/skills/src/loader/namespace.rs` takes the namespace from "the nearest valid plugin manifest above a skill path".
- `namespace_tests.rs` shows this works with `.codex-plugin`, `.claude-plugin` and `.cursor-plugin` manifests (`sample:skill`).
- So if `~/.agents/skills` points at a folder whose root holds the repo's `.claude-plugin/plugin.json`, Codex would likely still show `mattpocock-skills:` names. Pointing it at `skills/` alone would show plain names.
- How this interacts with symlinked roots is subtle (see the tests `symlinked_external_directories_do_not_inherit_plugin_namespace` and `ancestor_symlink_roots_preserve_inherited_plugin_namespace`). Not tested here.

## 8. Codex user skills folder and format

PARTLY.

- Docs: the USER scope is `$HOME/.agents/skills`. The REPO scope is `.agents/skills` in the working directory and its parents. ADMIN is `/etc/codex/skills`. Source: https://learn.chatgpt.com/docs/build-skills (redirected from developers.openai.com/codex/skills)
- Source: `codex-rs/ext/skills/src/host_roots.rs` also loads `$CODEX_HOME/skills` (`~/.codex/skills`), labelled "Deprecated user skills location ... kept for backward compatibility". The docs do not mention it.
- On this machine `~/.codex/skills` exists and is empty, and `~/.agents/skills` does not exist.
- Symlinks: "Codex supports symlinked skill folders and follows the symlink target" (build-skills).
- Format: "The `SKILL.md` file must include `name` and `description`", and skills "build on the open agent skills standard" (build-skills). That is the same frontmatter Claude Code uses, so the format is compatible.
- Layout differs from Claude Code:
  - Codex scans recursively up to `MAX_SCAN_DEPTH = 6` and skips hidden directories (`loader/mod.rs`, `loader/discovery.rs`).
  - So `skills/<category>/<name>/SKILL.md` works in Codex.
  - Pointed at the whole `skills/` tree, Codex would also load the `in-progress`, `misc` and `deprecated` skills.

## 9. When skill edits take effect

TRUE, and both tools pick them up live.

- Claude Code: "Claude Code watches skill directories for file changes". When you edit a skill under `~/.claude/skills/` or the project's `.claude/skills/`, it "picks up the change within the current session". If a skill doesn't appear, run `/reload-skills`. Source: https://code.claude.com/docs/en/skills
- Codex: "Codex detects skill changes automatically. If an update doesn't appear, restart Codex." Source: https://learn.chatgpt.com/docs/build-skills
- Neither tool keeps a cache for standalone skill folders.

## Takeaway

- Approach 2 is no-reinstall only for Claude Code. Codex always works from a copy that you must reinstall after each edit.
- Fully live options:
  - Approach 1 for Codex: `~/.agents/skills`, with a symlink to the repo or its `skills/`.
  - For Claude Code, either a skills-directory plugin at `~/.claude/skills/mattpocock-skills/`, which keeps the prefix, or a local-directory marketplace.
