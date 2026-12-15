# Overnight task queues for coding agents

Checked 2026-12-15 against the installed `mattpocock-skills` 1.3.2 files, the `mattpocock/skills` and `mattpocock/sandcastle` repos on GitHub, the Claude Code docs (code.claude.com), the Codex docs (developers.openai.com, which redirects to learn.chatgpt.com), the GitHub docs, the Grok Build docs (docs.grok.com), and the local `--help` output of Claude Code 2.1.345 and Codex CLI 0.178.0-alpha.5.

## Answer

Matt Pocock's plugin covers writing the tasks and checking the results. It does not run a queue. It has no loop, no scheduler, no timeout for a stuck run and no morning report. Its own docs send unattended work to a deterministic loop: Sandcastle, a shell script or a CI job.

Harry already has that loop. `harry-platform/ralph/run.sh` runs one fresh `claude -p` per unchecked story in a project's `PRD.md`, and it finished a full project on 2026-12-12 (38 iterations, see `ralph/logs/`). The recommendation is to keep that loop and fix four gaps in it, listed under [Recommendation](#recommendation).

## 1. Matt Pocock's skills

### What is installed

- The plugin ships 27 skills, listed in `.claude-plugin/plugin.json` of `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/`.
- The cache also holds `skills/in-progress/`, but `skills/in-progress/README.md` says these skills are "excluded from the plugin" and "can change or disappear without warning". They do not load as plugin skills.
- Upstream has nothing newer. The last commit on `main` is `4cf254e` (2026-12-15, "Rename the chief-of-staff skill to ea"), and the cache already contains that change (`.changeset/rename-chief-of-staff-to-ea.md`, `skills/in-progress/ea/`). `plugin.json` on `main` still says 1.3.2. Source: `gh api repos/mattpocock/skills/commits`.

### Skills that help with an overnight queue

| Step | Skill | Status | What it gives the queue |
|---|---|---|---|
| Write tasks | `grill-with-docs` | Stable | Interview that settles decisions before any task is written. |
| Write tasks | `to-spec` | Stable | One spec document, published to the tracker with the `ready-for-agent` label. |
| Write tasks | `to-tickets` | Stable | Tracer-bullet tickets, each "sized to fit in a single fresh context window", each with blocking edges and a `Status: ready-for-agent` line. Local tickets go to `.scratch/<feature>/issues/<NN>-<slug>.md`. |
| Write tasks | `triage` | Stable | Turns issues other people filed into `ready-for-agent` issues with an agent brief (`triage/AGENT-BRIEF.md`). |
| Write tasks | `wayfinder` | Stable | Planning only: "produce decisions, not deliverables". Most ticket types are HITL. Only research tickets run AFK. Not an overnight build tool. |
| Run tasks | `implement` | Stable | One ticket per session: drives `tdd`, runs typecheck and tests, commits, then runs `code-review` on the session's commits and commits the fixes. This is the right body for one loop iteration. |
| Run tasks | `implement-spec` | Stable | One orchestrating session runs implementer subagents in parallel worktrees and merges into one integration branch. |
| Check results | `code-review` | Stable | Two-axis review (Standards and Spec) of the diff since a fixed point. |
| Check results | `retro` | Stable | Suggests changes to checks, standards and steering files after a run. |
| Check results | `pr` | Stable | Shape of a PR body with before and after evidence. |
| Design a factory | `software-factory` | In progress | Vocabulary only (task, trigger, run, runner, orchestrator). `EXAMPLE-TASKS.md` describes an implementer task that "builds the ticket until the automated checks pass, and opens a draft PR", and a rework task that stops "after a set number of fails". `RUNNERS.md` surveys runners. It builds nothing. |
| Design a workflow | `loop-me` | In progress | Grilling that writes workflow specs to `workflows/*.md`. It runs no workflow. |
| Start one agent | `claude-handoff` | In progress | Writes a summary and starts one background agent with `claude --bg --name "<name>"`. One agent, not a queue. |
| Hand over context | `handoff` | Stable | Writes a dated handoff file to `$TMPDIR`. |

### What is missing

- **No runner.** No skill loops over tickets, starts runs on a schedule, or restarts a failed run. `.out-of-scope/new-skills.md` says the repo takes no new skills, because "most proposals are a specific workflow built out of grilling, `to-spec`, `to-tickets`, `implement` and friends".
- **The docs point elsewhere for AFK work.** `docs/engineering/implement-spec.md`: "For work that is truly AFK, a deterministic loop (Sandcastle, a shell script, a CI job) is faster, cheaper, and more reliable, because no agent makes the orchestration decisions."
- **`implement-spec` is not safe to leave alone.** The same page reports a five-ticket feature where "the review and fix loop took roughly four hours", and says the skill "doesn't yet say when to stop after that fix". On GitHub, blocked tickets do not start mid-run because the blocked-by count drops only when a blocker closes.
- **No stuck-run handling.** No skill sets a timeout, a retry cap or a failure state.
- **Triage states have gaps.** `docs/engineering/triage.md` lists the missing "implemented, awaiting verification" state: "Without it, an AFK runner can queue finished tickets again."
- **The spec looks like a ticket.** `docs/engineering/to-spec.md`: AFK agents that poll for `ready-for-agent` "will try to build the whole spec in one run". Exclude the parent spec in the loop prompt, or remove its label after `/to-tickets`.
- **No morning report.** Nothing collects what each run did.

### How the skills run unattended

- `to-tickets`, `to-spec`, `implement`, `implement-spec`, `triage` and `wayfinder` all set `disable-model-invocation: true`.
- In `claude -p`, "User-invoked skills and custom commands work. To run one, start the prompt with `/skill-name`" (code.claude.com/docs/en/headless). So `claude -p "/mattpocock-skills:implement <ticket>"` works.
- In `/loop`, they do not. "A scheduled fire only runs skills that Claude is allowed to invoke on its own", and skills marked `disable-model-invocation: true` "reach Claude as plain text instead of executing" (code.claude.com/docs/en/scheduled-tasks).

### Sandcastle

`github.com/mattpocock/sandcastle` is Matt Pocock's runner, separate from the skills plugin. It is a TypeScript library at v0.19.0 (released 2026-12-05), so its API can still change.

- `sandcastle init` scaffolds `.sandcastle/main.mts` and `prompt.md`, with templates `simple-loop`, `sequential-reviewer`, `parallel-planner` and `parallel-planner-with-review` (`docs/guide/loops-tasks-and-timeouts.md`).
- Tasks come from GitHub Issues labelled `Sandcastle`, from Beads, or from a custom tracker such as a `TODO.md`.
- The loop stops on a completion signal, `<promise>COMPLETE</promise>`, or after `maxIterations`.
- An idle timeout fails a run that prints nothing for `idleTimeoutSeconds`.
- On macOS 14 or later the default sandbox is Seatbelt, with nothing to install (`docs/guide/guide-seatbelt.md`).
- A branch strategy decides where commits land: `head`, `merge-to-head` or a named `branch`, the last two in a worktree under `.sandcastle/worktrees/` (`docs/guide/where-commits-land.md`).
- The agent logs in through `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`, or an API key (`docs/guide/quick-start.md`). Codex and Copilot CLI have their own guides.

## 2. Claude Code

### Headless loop with `claude -p` (the Ralph loop)

- `claude -p` exits 0 on success and non-zero on failure (code.claude.com/docs/en/headless).
- With no mode set, `claude -p` starts in Manual mode, and "a call that needs approval is denied unless something approves it" (headless).
- `--permission-mode auto` has a classifier review each action. When it blocks "3 times in a row or 20 times total", a `-p` run with no permission host "does not abort" and keeps working (code.claude.com/docs/en/permission-modes).
- `--permission-prompts none` denies anything that would wait on a prompt and removes `AskUserQuestion`, so a run never waits for a person. The docs' unattended example is `claude -p "<prompt>" --permission-mode auto --permission-prompts none` (headless).
- `--dangerously-skip-permissions` is "Recommended only for sandboxes with no internet access" (`claude --help`).
- `--output-format json` adds `total_cost_usd` and `session_id`, so each log records cost and the session to resume (headless).
- `--max-budget-usd` caps spend in `-p` runs (`claude --help`).
- `--bare` skips hooks, skills, plugins and `CLAUDE.md`, and it does not use the subscription login (headless). Do not use it for this loop, because the loop needs `AGENTS.md` and the plugin.
- SIGTERM ends a run with exit code 143 (headless). macOS has no `timeout` command (checked on macOS 15.2), so a per-run time cap needs a wrapper such as `perl -e 'alarm shift; exec @ARGV'`.

### `/loop` and ScheduleWakeup

- `/loop` runs a prompt on an interval "while the session stays open". With no interval, Claude picks a delay "between one minute and one hour" and can stop the loop with `ScheduleWakeup` and `stop: true` (scheduled-tasks).
- Tasks fire "only while Claude Code is running and idle". There is "No catch-up for missed fires". Recurring tasks expire after 30 days (scheduled-tasks).
- Every iteration shares one context window, and user-invoked skills such as `implement` do not run. It suits polling a PR, not working a queue of stories.

### Desktop scheduled tasks

- A local task "only fires while the app is open and your computer is awake". If the computer sleeps through a run, the run is skipped, and one catch-up run starts on wake (code.claude.com/docs/en/desktop-scheduled-tasks).
- **Keep computer awake** in Desktop settings prevents idle sleep, but "Closing the laptop lid still puts it to sleep".
- Each task can use a **Worktree** and has its own permission mode. A run stalled on a permission prompt waits until someone answers it.
- The minimum interval in the forms is one hour. Each run is one session, so it does one task, not a queue.

### Cloud scheduled tasks (`/schedule`, formerly routines)

- Research preview. Available on Pro, Max, Ultra, Team and Enterprise (code.claude.com/docs/en/routines).
- Each run clones the repo, starts in auto mode, and pushes to a `claude/` branch "unless your prompt directs it to push to another branch".
- Limits: 100 scheduled runs per hour per account, 30 **Run now** or API fires per hour per task, and a minimum interval of one hour. Runs draw down subscription usage. With no usage credits, runs past the plan limit are rejected until the window resets.
- `/schedule why did my nightly review do nothing this morning?` lists recent runs and reads their logs.

### Cloud sessions (`claude --cloud`)

- "Each `--cloud` command creates its own cloud session that runs independently", and the session "keeps running after you close your laptop" (code.claude.com/docs/en/claude-code-on-the-web).
- Usage "counts toward your plan's usage limits", with "no separate charge for the cloud VM".
- When a session completes, you create a PR from claude.ai/code or pull it into the terminal with `claude --teleport`.
- A fresh clone has no gitignored files, no local models and no downloaded data.
- The routines page shows a cap on "tasks Claude can work on at the same time" but gives no number.

### GitHub Actions (`anthropics/claude-code-action@v1`)

- Automation mode runs a `prompt` on any event, including `schedule`. Interactive mode answers `@claude` mentions on issues and PRs (code.claude.com/docs/en/github-actions).
- Auth is `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`, which uses the subscription, or `ANTHROPIC_API_KEY`.
- Cost is GitHub Actions minutes plus tokens. The docs suggest `--max-turns` in `claude_args`, a workflow timeout and concurrency controls.
- Plugins load through `plugin_marketplaces` and `plugins` inputs, so `/mattpocock-skills:implement` can run in a workflow.

### `/batch`

`/batch <instruction>` splits one large change into 5 to 30 units and runs one background subagent per unit in its own worktree. Each "opens a PR or reports what happened" (code.claude.com/docs/en/commands). It needs plan approval first, so it fits one wide change, not a list of separate stories.

### Worktrees

- `claude --worktree <name>` creates `.claude/worktrees/<name>/` on branch `worktree-<name>`, from the default branch unless `worktree.baseRef` is `"head"` (code.claude.com/docs/en/worktrees).
- `-p` runs skip the trust check, and Claude does not clean up their worktrees.
- "A worktree holds only what git tracks", so `.env`, `node_modules` and `data/` are missing unless `.worktreeinclude` copies them.

### Keeping the Mac awake

- `caffeinate -i <utility>` holds an idle-sleep assertion while the utility runs. `-s` prevents system sleep, but "only when system is running on AC power" (`man caffeinate`).
- Neither stops sleep when the lid closes on battery. `run.sh` already wraps itself in `caffeinate -i`.

## 3. Codex

- **`codex exec`.** Non-interactive run. "By default, `codex exec` runs in a read-only sandbox". `--sandbox workspace-write` allows edits, `--approve-for-me` routes approvals through automatic review, and `--full-auto` is "no longer supported" (learn.chatgpt.com/docs/non-interactive-mode).
- **Flags for a loop.** `codex exec --help` lists `--worktree` ("Run the session in a new managed Git worktree"), `--json`, `-o <file>` for the last message, `--ephemeral`, and `--dangerously-bypass-approvals-and-sandbox`.
- **Auth.** `codex exec` reuses the saved CLI login. The docs call API keys "the right default for automation".
- **Codex cloud.** "Each task has its own workspace and can keep working while your computer is asleep". You review the diff, then "commit or open a pull request when you're ready" (learn.chatgpt.com/docs/cloud).
- **Linear.** Assigning a Linear issue to Codex "creates a cloud chat", but Codex does not open the PR on its own (learn.chatgpt.com/docs/third-party/linear).
- **GitHub.** The GitHub page documents only `@codex review` and `@codex security review` (learn.chatgpt.com/docs/third-party/github). The Codex GitHub Action runs `codex exec` with an OpenAI API key (learn.chatgpt.com/docs/github-action).
- **Scheduled tasks.** These run in the ChatGPT app. Local ones need "the computer on and the app running", can use a background worktree, and "run unattended with your default sandbox settings". The **Scheduled** view "acts as your inbox" (learn.chatgpt.com/docs/automations).
- **Queue or batch.** No documented task queue. `codex queue` queues a message for an existing session (`codex queue --help`), which is not a list of tasks.
- **Usage.** "Local messages and cloud chats share your plan's usage allowance". Plus has five-hour windows, Pro has no five-hour limit, and weekly limits may apply (learn.chatgpt.com/docs/pricing).

## 4. GitHub Copilot cloud agent

- GitHub now calls the coding agent "Copilot cloud agent" (docs.github.com, create-a-pr).
- Assign an issue to **Copilot** under **Assignees**, and "Copilot will start working on the task, raise a pull request, then request a review from you when it's finished" (use-cloud-agent-on-github).
- To ask for changes, mention `@copilot` in a PR comment. Workflows do not run on Copilot's pushes until you click "Approve and run workflows", unless you turn that check off.
- "Copilot can only work on one branch at a time and can open one pull request per task". A session on GitHub Actions has "a maximum execution time of 59 minutes", which "cannot be extended" (about-cloud-agent).
- Billing is in AI credits: 1 credit is $0.01. Copilot Pro includes 1,500 credits a month and Pro+ 7,000 (usage-based-billing-for-individuals). Cloud and Actions compute share the monthly GitHub account allowance (about-cloud-agent).
- The docs I read do not say whether you can assign many issues in one action. Assigning each issue in turn starts one session each.
- Copilot CLI also runs headless: `copilot --autopilot --yolo --max-autopilot-continues 10 -p "<prompt>"`, and the docs advise setting a continuation or AI credit limit (docs.github.com, copilot-cli autopilot).

## 5. Grok Build

- **Headless.** `grok -p "<prompt>"` with `--always-approve` to "Auto-approve tool executions", `--output-format json`, and `--no-auto-update` for automation (docs.grok.com/build/cli/headless-scripting). Exit codes are not documented.
- **Cloud Agents.** These "run in isolated VMs in the cloud", work on a separate branch, can open PRs, and "You can run as many agents as you want in parallel" (docs.grok.com/build/agents-window/cloud-agent).
- **Triggers.** Web, Desktop, Slack, Linear, the API, and a GitHub comment trigger, which the page writes as `@cursor`.
- **Plans.** Cloud Agents need "Premium and higher, Teams, Enterprise, or a legacy paid plan" and draw usage "at the selected model's rate". The page gives no numeric limits.

## Comparison

| Approach | Runs on | How tasks are listed | Isolation | Failures and stuck runs | Morning review | Cost and limits | Setup |
|---|---|---|---|---|---|---|---|
| `ralph/run.sh`: shell loop over `claude -p` | Mac, lid open | `- [ ]` stories in `projects/<name>/PRD.md` | One branch per night, `ralph/<date>`, in the main checkout | Story marked `- [!]` with the question in `progress.md`. Loop stops on any non-zero exit. No per-run timeout today. | `git log main..ralph/<date>`, `progress.md`, `- [!]` stories, one log per iteration | Claude plan usage. A usage limit ends the night. | Done |
| `/loop` and ScheduleWakeup | Mac, session open | One prompt, or `loop.md` | Whatever the session uses | Missed fires are dropped. User-invoked skills do not run. | Scroll the session | Plan usage | Low |
| Desktop scheduled task | Mac, app open and awake | One prompt per task | Optional worktree per run | Skipped while asleep, one catch-up on wake. A permission prompt stalls the run. | Run history in Desktop | Plan usage | Low |
| Cloud scheduled task (`/schedule`) | Anthropic cloud | One prompt per task, hourly at most | Fresh clone, `claude/` branch | Auto mode. Repeated blocks leave a prompt waiting. Over-limit runs are rejected. | Run list on claude.ai, `/schedule` questions | Plan usage, 100 runs per hour | Low |
| Cloud sessions (`claude --cloud`) | Anthropic cloud | One command per task, in parallel | Fresh clone per session | Each session fails alone. Undocumented cap on sessions at once. | claude.ai/code diff, create PR, `--teleport` | Plan usage, no VM charge | Low |
| `claude-code-action` | GitHub Actions | Issues, labels, `@claude`, cron | Fresh runner, branch or PR | `--max-turns`, workflow timeout, concurrency group | PRs and run logs | Actions minutes plus plan or API tokens | Medium |
| `/implement-spec` | Mac, session open | `to-tickets` tickets with blocking edges | Worktree per ticket, one integration branch | Review and fix loop can run for hours | Integration branch, draft PR | Plan usage, many subagents | Low |
| Sandcastle | Mac in Seatbelt, or cloud sandboxes | GitHub Issues, Beads, or a custom list | Worktree and named branch | Idle timeout, `maxIterations`, completion signal | Commits on the branch, run log | Plan usage through an OAuth token | Medium, pre-1.0 library |
| `codex exec` loop | Mac, lid open | Your own list | `--worktree` per run | Your script handles it | `-o` and `--json` logs | ChatGPT plan, shared with cloud | Medium |
| Codex cloud and Linear | OpenAI cloud | One task per chat, Linear assignment | Own workspace per task | Not documented | Diff, then you open the PR | ChatGPT plan, cloud costs more | Low |
| Copilot cloud agent | GitHub Actions or cloud sandbox | Issues assigned to Copilot | One branch and PR per task | Session stops at 59 minutes | PR with review request | AI credits, 1,500 a month on Pro | Low |
| Grok Build | Mac (`grok -p`) or Grok cloud VMs | Prompts, Slack, Linear, API | Separate branch per cloud agent | Not documented | PRs | Plan usage, Premium or higher | Medium |

## Recommendation

Keep the Claude Code shell loop in `harry-platform/ralph/run.sh`, and fix its four gaps.

**Why this one.**

- It already works: 38 logged iterations on 2026-12-12 finished two projects' stories with one commit each.
- Harry's projects need the Mac. mflux draws pictures locally, the clipper reads downloaded videos in gitignored `data/`, and both depend on `node_modules` or a local `uv` environment. A cloud clone has none of these.
- A fresh `claude -p` per story gives each story a clean context. Matt Pocock's own docs recommend a deterministic loop for AFK work.

**The four gaps.**

1. The loop runs in the main checkout. It refuses a dirty tree and switches branches, so Harry cannot work in the repo while it runs.
2. No per-run time cap. A hung command stalls the whole night.
3. Any non-zero exit stops the night, even one failed story.
4. `--permission-mode auto` without `--permission-prompts none` still lets Claude call `AskUserQuestion`.

### Setup steps

1. **Make `claude` callable.** The CLI is not on `PATH`. The Desktop copy lives at `~/Library/Application Support/Claude/claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude`, and that path changes with every update. Export `CLAUDE_BIN` with the current path before each run, which `run.sh` already reads.
2. **Give the loop its own checkout.** Run once:

   ```bash
   cd ~/Documents/GitHub/harry-platform
   git worktree add ../harry-platform-night main
   ```

   Install each project's dependencies there once (`npm install`, `uv sync`), and copy or link the `data/` folders a project's checks need. Start the loop from `../harry-platform-night/ralph/run.sh`. The main checkout stays free, and dependencies persist between nights.
3. **Change the `claude` call in `run.sh`** to:

   ```bash
   perl -e 'alarm shift; exec @ARGV' 5400 \
     "$CLAUDE" -p --permission-mode auto --permission-prompts none \
     --output-format json "$(cat ralph/prompt.md)

   Project folder: $PROJECT"
   ```

   The `perl` wrapper kills a run after 90 minutes. `--permission-prompts none` stops any wait for a person. JSON output records `total_cost_usd` and `session_id` in each log, so `claude --resume <session_id>` opens any iteration in the morning. The `<ralph>COMPLETE</ralph>` check still works, because the marker sits inside the JSON `result` string.
4. **Retry once, then stop.** Count consecutive failures in the loop. Go on to the next iteration after the first failure, and stop after the second. The prompt already takes the first `- [ ]` story, so a retry works on the same story. A real usage limit fails twice and ends the night as before.
5. **Write the stories with the skills.** Run `/grill-with-docs` on the idea, then write the stories into `PRD.md` with the `to-tickets` slicing rules: one vertical slice per story, each "sized to fit in a single fresh context window", each with a `Done when:` check. Keep the `PRD.md` format, because `run.sh` and `harry-platform/AGENTS.md` use it.
6. **Start it at night.** Plug in the Mac, leave the lid open, and run `ralph/run.sh <project> 20`. The script already wraps itself in `caffeinate -i`.
7. **Review in the morning.** Read `git log --oneline main..ralph/<date>`, the `- [!]` stories in `PRD.md`, and "Open questions" in `ralph/progress.md`. Then run `/mattpocock-skills:code-review main` in an interactive session on the night branch, and run `/mattpocock-skills:retro` if the night went badly. Merge, or push and open a PR.

### When to pick the runner-up

Pick **Claude Code cloud sessions** (`claude --cloud "<story>"`, one per story) when the Mac cannot stay on and open, or when the stories need nothing outside git: no local models, no downloaded data, no untracked files. Each session keeps running with the laptop closed, uses the same Claude plan, and ends with a diff you turn into a PR on claude.ai/code. The cost is lost order: sessions run in parallel and do not see each other's work, so only stories with no blocking edges between them fit.

Pick **Sandcastle** instead of the shell loop when you want stories to run in parallel on one night, or want the agent inside a Seatbelt sandbox with a built-in idle timeout. It needs Node, a `.sandcastle/` folder, and tolerance for a pre-1.0 library.

## Sources

Checked on 2026-12-15.

- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/.claude-plugin/plugin.json`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/README.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/engineering/README.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/engineering/{ask-matt,to-spec,to-tickets,implement,implement-spec,triage,wayfinder}/SKILL.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/engineering/triage/AGENT-BRIEF.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/in-progress/README.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/in-progress/{software-factory,loop-me,claude-handoff}/SKILL.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/in-progress/software-factory/{EXAMPLE-TASKS,RUNNERS}.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/productivity/handoff/SKILL.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/docs/engineering/{implement-spec,to-spec,triage}.md`
- `/Users/keran/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/.out-of-scope/new-skills.md`
- https://github.com/mattpocock/skills (commits on `main` through `4cf254e`)
- https://github.com/mattpocock/sandcastle (README, `docs/guide/quick-start.md`, `loops-tasks-and-timeouts.md`, `guide-seatbelt.md`, `where-commits-land.md`, release v0.19.0)
- `/Users/keran/Documents/GitHub/harry-platform/ralph/run.sh`, `ralph/prompt.md`, `ralph/progress.md`, `ralph/logs/`, `AGENTS.md`
- `claude --help` (Claude Code 2.1.345), `codex --help`, `codex exec --help`, `codex queue --help` (Codex CLI 0.178.0-alpha.5), `man caffeinate`
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/desktop-scheduled-tasks
- https://code.claude.com/docs/en/routines
- https://code.claude.com/docs/en/claude-code-on-the-web
- https://code.claude.com/docs/en/github-actions
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/worktrees
- https://code.claude.com/docs/en/commands
- https://learn.chatgpt.com/docs/non-interactive-mode (redirected from developers.openai.com/codex/noninteractive)
- https://learn.chatgpt.com/docs/cloud (redirected from developers.openai.com/codex/cloud)
- https://learn.chatgpt.com/docs/automations
- https://learn.chatgpt.com/docs/pricing
- https://learn.chatgpt.com/docs/third-party/linear
- https://learn.chatgpt.com/docs/third-party/github
- https://learn.chatgpt.com/docs/github-action
- https://learn.chatgpt.com/docs/environments/git-worktrees
- https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent
- https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-a-pr
- https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github
- https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-individuals
- https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/use-autopilot-mode
- https://docs.grok.com/build/cli/headless-scripting.md
- https://docs.grok.com/build/agents-window/cloud-agent.md
