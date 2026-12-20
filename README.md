# claude-config

Shared Claude Code configuration: global instructions, skills, and agents. This repo is the source of truth; `~/.claude/` links to it.

## Layout

| Directory | Installs to | Contents |
|---|---|---|
| `home/` | `~/.claude/` | Global `CLAUDE.md`, skills and agents used in every project |
| `infra/` | `<project>/.claude/` | Skills for projects that define cloud infrastructure, whatever the application language |

## Setup

1. Link `~/.claude/` to `home/`, so edits here take effect without copying. Link each skill folder rather than all of `skills/`, because Claude Code keeps its own `skills/synced/` there. Move any existing `CLAUDE.md`, `agents/`, or skill folder of the same name out of the way first.

   Windows, from the repo root. Junctions (folder links) need no admin rights; a file link does, so `CLAUDE.md` is copied:

   ```powershell
   New-Item -ItemType Junction -Path $HOME\.claude\agents -Target $PWD\home\agents
   Get-ChildItem -Directory home\skills | ForEach-Object { New-Item -ItemType Junction -Path $HOME\.claude\skills\$($_.Name) -Target $_.FullName }
   Copy-Item home\CLAUDE.md $HOME\.claude\
   ```

   Linux, macOS, or WSL, from the repo root (from WSL, use the Windows checkout under `/mnt/c/` so both share one copy):

   ```sh
   ln -s "$PWD/home/CLAUDE.md" "$PWD/home/agents" ~/.claude/
   for s in home/skills/*/; do ln -s "$PWD/$s" ~/.claude/skills/; done
   ```

2. `docs-researcher` runs the Context7 MCP server through `npx`, so Node.js must be on `PATH`.
3. Restart Claude Code. `/init-project`, `/init-claude-configs`, and `/feature` should appear in the slash-command list and the agents under the Agent tool.
4. After adding a skill, link it as in step 1. On Windows, after editing `CLAUDE.md`, copy it again.

`.gitattributes` checks every file out with LF line endings, so WSL reads the same bytes Windows does.

Project-level skills and agents (`coding`, `testing`, `review`, `deps`, `coder`, `test-writer`) are not copied; `/init-claude-configs` generates them for the project's own stack (see below).

Projects that define cloud infrastructure also get the `infra/` skills:

```powershell
Copy-Item -Recurse -Force infra\skills <project>\.claude\
```

```sh
cp -r infra/skills <project>/.claude/
```

## What is in `home/`

### `CLAUDE.md`

Global rules for every session: no em dashes, no agent co-author lines, favour quality over development cost, reproduce bugs end-to-end before fixing, fix any lint or test failure you see, load the `concise` skill before replying, load the `write-code` skill before writing code, load the `write-tests` skill before writing tests, and load the `write-docs` skill before writing documentation.

The generated project skills layer on these: `coding` on `write-code`, `testing` on `write-tests`. The global skills hold what is true in every repo; the project skills hold only what is specific to one.

### Skills

| Skill | Invoke | What it does |
|---|---|---|
| `concise` | Loaded automatically by `CLAUDE.md` | Rules for every reply: lead with the answer, gloss jargon on first use, keep task reports to a paragraph plus bullets, and make every `AskUserQuestion` option concrete and tweakable. |
| `write-code` | Loaded automatically by `CLAUDE.md` before any code is written | Coding standards in six steps: find existing code and the right file location first, DRY with judgement, readable names and small functions, abstractions only with two real uses, validate at the boundary and test every behaviour, then lint, re-read the diff, and ask `simplifier` when the diff outgrows the problem. |
| `write-tests` | Loaded before writing or editing any test; preloaded by `test-writer` | Test standards for any language: find the runner and existing fixtures first, one behaviour per test, assertions that can actually fail, names that state the expected result, mocking only at boundaries, no sleeps or ordering between tests, and a failing test left in place when it exposes a real bug. |
| `write-docs` | Loaded automatically by `CLAUDE.md` before any documentation is written; preloaded by `docs-writer` | House style for prose docs: lead with the answer, second person and present tense, every claim concrete, say why rather than what, no marketing words, own the caveats. Defines one purpose per page type (`docs/spec/`, `docs/how-to/`, `docs/explanation/`, `README.md`) and the never list: no documenting private functions, no hand-editing generated `docs/reference/`, no TODOs left in a page. |
| `init-project` | `/init-project <one-line description>` (user only) | Requirements interview in five rounds (product, architecture, design, stack, infrastructure), then writes `docs/spec/*.md` and a `## Project spec` section in the project `CLAUDE.md` so future sessions find the spec, then points to `/init-claude-configs`. Never writes code. |
| `init-claude-configs` | `/init-claude-configs [directory]` (user only) | Generates the project's `.claude/` for its own stack. Reads manifests, lockfiles, tool config, CI, tests, and representative source into a fact sheet; interviews for what the code cannot answer (everything, on a greenfield repo); runs every check command before writing it down; then writes the `coding`, `testing`, `review`, and `deps` skills and the `coder` and `test-writer` agents from the templates in `references/`, a `.claude/settings.json` that allows edits and verified check commands in the project, allows `git` branch/checkout/commit, asks before `git push` and `gh pr create`, denies reading `.env` files and private keys, denies hand-edits to lockfiles and generated files, and carries a format-on-write hook, a `SessionStart` hook that reports copied files that have drifted from `~/.claude/`, plus a `docs/reference/` regeneration or staleness hook where the stack supports one, plus a `## Project skills` section in the project `CLAUDE.md`. Refuses to start without `docs/spec/` and points to `/init-project`. Re-run it when the stack changes: it reads each of the six files that already exists before rewriting it, refreshes what the template generated, and asks before dropping or rewriting anything hand-written that the new facts contradict. |
| `feature` | `/feature <request>` (user only) | Builds a feature end to end in the main session, which only orchestrates. `planner` writes a plan of steps under about 500 lines each, and you approve it before anything is written. Then for each step: `test-writer` writes failing tests from the acceptance criteria, `coder` makes them pass without touching them, the `coding` checks run, and `code-reviewer` and `security-reviewer` (deep on security-sensitive steps, light otherwise) review in parallel, once. `coder` then fixes every BLOCKER and fixes or records a reason for each SHOULD-FIX, and the checks rerun; a BLOCKER it cannot fix escalates to you. Each step is committed with the plan's message. It ends with `/review`'s whole-branch pass including slow tests, where only BLOCKERs send work back, for at most three rounds that review only the fixes, then a pull request. Work files (plan, progress, findings, won't-fix decisions) live in gitignored `.feature/<branch>/` and are deleted once the PR is open. They are the source of truth: the session re-reads them at every step (only the current step's part of the plan) instead of trusting its own long context, sends all test and check output to logs there and reads back only the tail and the failures, and running `/feature` with no request on that branch resumes after the last milestone. `test-writer` and `coder` start fresh each step and are continued through that step's fixes; reviewers start fresh every round. Needs `/init-claude-configs` first. |

### Agents

All agents are read-only except `docs-writer`. Claude picks them from their descriptions; you can also ask for one by name.

| Agent | Model | What it does |
|---|---|---|
| `planner` | opus | Turns a feature request into ordered steps, each a green, committable slice under about 500 lines with goal, files, full interfaces, testable acceptance criteria, dependencies, a security-sensitive flag, and a commit message. Returns questions instead when the request is ambiguous, and revises only uncommitted steps when the plan proves wrong. Returns the plan; `/feature` writes it to disk. |
| `code-reviewer` | opus | Reviews the diff against `origin/main`, or against a base named in the prompt (a branch, commit, or tree id). Skips findings that a decisions file named in the prompt records as won't-fix. Reports BLOCKER / SHOULD-FIX / NIT as `file:line - problem - fix`, or `LGTM`. Keeps per-project memory of recurring issues. Preloads the `write-code` and `write-tests` skills, and loads the project's `coding` and `testing` skills when it has them, so the same agent judges idiom by whatever stack it is pointed at. Judges tests in the diff against `write-tests`, plus the diff-only checks: behaviour changed with no test, assertions loosened instead of updated, new branches left uncovered, tests deleted while their behaviour stayed. |
| `security-reviewer` | opus | Audits the diff for authz gaps, injection, leaked secrets, over-broad IAM, risky dependencies. Reports only what the diff introduces, ordered by severity. Takes the same base and decisions file as `code-reviewer`, plus `depth: light` for a changed-lines pass instead of the default deep trace of every untrusted input. |
| `simplifier` | sonnet | Finds code the diff added that can be deleted or inlined: single-use wrappers, impossible guards, orphans, tests that cannot fail. Only proposes changes that reduce line count. |
| `docs-writer` | sonnet | The only agent that edits files, and only `README.md` and `docs/`. Keeps `docs/spec/` current, writes how-tos and explanations. Runs every snippet before writing it. Preloads the `write-docs` skill, which holds the house style and page types; the agent itself only adds the delegation rules - establish the subject from the repo rather than the prompt, and report gaps instead of guessing. |
| `docs-researcher` | haiku | Answers "how do I call this API at the version this project has installed". Checks `uv.lock` / `npm ls` first, then Context7, then official docs. Returns version, snippet, gotchas, source. |

## What `/init-claude-configs` generates

Six files plus `settings.json` under `<project>/.claude/`, each written for the project's language, framework, and toolchain. A rule that would be true in any repo is left to `write-code` and `write-tests`; these hold only what is specific to this one, each convention with the file that shows it.

| File | Invoke | What it holds |
|---|---|---|
| `skills/coding/SKILL.md` | Loaded before writing code, after `write-code` | Stack table with runner prefix, where each kind of file lives, framework and dependency idioms the code shows, the checks table (format, lint, types, fast and slow tests, build, a security scan where the repo configures one, and the dependency scan from `/deps audit` - every command verified before it was written), and how dependencies are added. |
| `skills/testing/SKILL.md` | Loaded before writing tests, after `write-tests` | Runner and config already in force (markers, plugins, coverage threshold), test layout, shared fixtures to reuse, and the framework idioms. |
| `skills/review/SKILL.md` | `/review [base branch]` (user only) | Runs the checks table from `coding`, then dispatches `code-reviewer`, `security-reviewer`, and `simplifier` in parallel and merges their findings into one BLOCKER / SHOULD-FIX / CONSIDER list, ending with whether the branch is mergeable. Reports only. |
| `skills/deps/SKILL.md` | `/deps add <pkg>`, `/deps audit`, `/deps upgrade [pkg]` | Dependency changes through the package manager only, never hand-written versions. `add` checks the need first and reports the resolved version; `audit` reports outdated and vulnerable packages without changing anything; `upgrade` asks `docs-researcher` for breaking changes before touching one package at a time. Refuses versions released less than 7 days ago so a hijacked release has time to be caught: natively where the manager supports it (`uv --exclude-newer`, `npm --before`), otherwise by checking the registry's release date and pinning the newest old-enough version. The template carries verified command sets for `uv`, `poetry`, `pip`, and `npm`; any other manager is looked up and verified in the repo. |
| `agents/coder.md` | Agent tool, opus | Implements a scoped change and runs the checks. Preloads `write-code`, `write-tests`, `coding`, `testing`. Stops and reports rather than guessing on an ambiguous task; never touches `.claude/`, `docs/`, CI, or manifests. Treats tests it is handed as the specification: makes them pass and reports one it thinks is wrong instead of editing it. Fixes every review BLOCKER, and fixes each SHOULD-FIX or records why not in the decisions file. |
| `agents/test-writer.md` | Agent tool, opus | Writes tests only, under the test directory `testing` names. Preloads `write-tests` and `testing`. Given acceptance criteria for code that does not exist yet, writes from the criteria and interfaces and checks each test fails for the missing behaviour. |

On a greenfield repo the checks table is marked unverified until the first coding session has run every row.

It also adds `.feature/` to `.gitignore`, and copies the eight files from `home/` that the generated config depends on into the project, so the project does not need this repo installed on the machine using it, and so every rule a session loads is visible in the repo:

| Copied to | Needed by |
|---|---|
| `skills/write-code/SKILL.md` | `coder`, `planner`, and every session before it writes code |
| `skills/write-tests/SKILL.md` | `coder`, `test-writer` |
| `skills/feature/SKILL.md`, `agents/planner.md` | `/feature` |
| `agents/code-reviewer.md`, `agents/security-reviewer.md`, `agents/simplifier.md` | `/review` |
| `agents/docs-researcher.md` | `/deps upgrade` |

A copy never loads alongside the original - Claude Code picks one. Which one differs by kind: for skills, `~/.claude/` wins, so on a machine with this repo installed the copied `write-code`, `write-tests`, and `feature` never load; for agents, the project wins, so the copied `planner` and reviewer agents are what runs everywhere, including here. A stale copied agent quietly replaces the one in `home/`, which is why the drift check exists.

Each copy carries a provenance line naming its source and the date, `.claude/settings.json` denies edits to it and carries a `SessionStart` hook that reports any copy that has drifted from `~/.claude/` (silent on a machine that has no `~/.claude/` to compare against), and re-running `/init-claude-configs` diffs each copy against the current source and asks before overwriting a hand-edit. Fix a problem with one of these in `home/` and re-run the skill; never edit the copy. The `aws-cdk` skill also uses `docs-researcher` and says to do the lookup by hand when it is not there, rather than answering from memory.

## What is in `infra/`

Skills for projects that define cloud infrastructure. Copy `infra/skills` into `<project>/.claude/` only when the repo has infrastructure code; they are not global.

| Skill | Invoke | What it does |
|---|---|---|
| `aws-cdk` | Loaded before touching CDK code | Conventions for AWS CDK in TypeScript: stack layout and props over globals, L2 constructs over `Cfn*`, generated physical names, grant methods over wildcard IAM, `RemovalPolicy.RETAIN` on stateful resources, and the `tsc` / `cdk synth` / `cdk diff` / `assertions` loop that has to pass. Never deploys or destroys on its own. |

## Greenfield project

1. Create the repo and `cd` into it.
2. Run `/init-project <one-line description>`. Answer the interview; say "you decide" for anything you do not care about and it is recorded in `docs/spec/assumptions.md`. Stop early if you must; unresolved items go to `docs/spec/open-questions.md`.
3. Confirm the final summary. The skill writes `docs/spec/` and a `CLAUDE.md` pointing at it, then asks whether to commit.
4. Run `/init-claude-configs`. It reads `docs/spec/stack.md`, asks about whatever the spec leaves open, and writes the `coding`, `testing`, `review`, and `deps` skills and the `coder` and `test-writer` agents for that stack. Restart the session afterwards - skills and agents are discovered at session start.
5. Add `cp -r infra/skills <project>/.claude/` if the project defines cloud infrastructure.
6. Build from the spec, one feature at a time with `/feature <request>`. When a design changes, update the spec file in the same commit; `docs-writer` can do this.

## Brownfield project

1. `cd` into the existing repo. If it already has a `CLAUDE.md`, keep it; `init-project` only adds or replaces the `## Project spec` section.
2. Run `/init-project <one-line description>`. It reads the README, manifests, entry points, and data models first and only asks about what the code does not answer. Where the code and your answer disagree, it reports the gap rather than papering over it. `/init-claude-configs` will not start without the spec it writes.
3. Run `/init-claude-configs`. It builds the stack fact sheet from the lockfile, tool config, CI, tests, and source, asks only about what the code does not answer, verifies every check command, and writes the skills and agents. Where the code and your answer disagree, it asks which stands rather than papering over it.
4. Add the `infra/` skills if the repo already has CDK code.
5. Run `/deps audit` for a first picture of outdated or vulnerable dependencies. Plan majors separately; do security fixes first.
6. Before the first non-trivial change, run `/review` so the reviewer agents' project memory starts with the repo's existing conventions.
