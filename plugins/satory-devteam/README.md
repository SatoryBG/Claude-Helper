# satory-devteam - a team of AI agents for software development

A Claude Code plugin. It takes a small software project from the idea to production: you approve the
specification, the plan and the production release, and everything in between runs autonomously.

```
/satory-devteam:analyst ───► SPEC.md ──► ✋ approval
/satory-devteam:architect ─► ARCHITECTURE.md + UI.md + plan ──► ✋ approval
/satory-devteam:build ─────► for every task:
                             Dev → Reviewer → QA → UI reviewer → Security → Docs → commit + push → staging
                             (every send-back starts again from the Reviewer; up to 33 rounds, then escalation)
/satory-devteam:release ───► ✋ approval ──► production
```

What reaches GitHub (`origin`) and when: the task's branch `satory/T-…` after every step of a round
(Dev, QA, Docs, a block - a copy of the work in progress, forced since resuming rebases it; CI runs only
on `main`); `main` when a task is finished (the branch on GitHub is then deleted), and after every change
between two tasks (a queued request or answer, the planner's new tasks). A failed push never stops the
work; `task finish` reports it as `push_error`. `"push_task_branch": false` in `.satory/project.json`
keeps the task branches local.

## Commands

| Command | What it does |
|---|---|
| `/satory-devteam:setup` | Prepares the machine: tools, git identity, GitHub login. Once per machine. |
| `/satory-devteam:analyst <name or GitHub repo> [idea]` | Interview → `docs/SPEC.md`. Clones a given repo, creates a new private repo or works locally only. |
| `/satory-devteam:architect` | Stack (chosen together with you), architecture, ADRs, UI guide, `.satory/project.json`, task plan. |
| `/satory-devteam:build [milestone=M2] [max=N] [rounds=33]` | Autonomous workflow over the tasks in the plan. Run it again to continue. |
| `/satory-devteam:stop [cancel]` | The running build stops after the step that runs now (its result recorded); `/satory-devteam:build` goes on from the next step. `cancel` takes it back. |
| `/satory-devteam:status` | How far the project has got and what is left; then, if you want, your answers to the questions and the blocked tasks (`view` for the report only). |
| `/satory-devteam:request [what you found or want]` | A new input at any time - a defect, a change, an idea: the analyst puts it into the SPEC, the architect into the architecture and the plan. No restart of a running build. |
| `/satory-devteam:design [brief \| show \| use <direction>]` | A new design of the app as a UX consultant makes it - audit, directions as mockups, every page designed, the tasks that build it; the build runs it at the next boundary. `show` shows the result. |
| `/satory-devteam:release [version]` | Production after explicit approval. Production gets the same Docker image that passed staging. |

## Agents

`satory-devteam:dev`, `satory-devteam:devops`, `satory-devteam:reviewer`, `satory-devteam:qa`,
`satory-devteam:ui-reviewer`, `satory-devteam:security`, `satory-devteam:docs`, `satory-devteam:auditor`
(milestone review of the data rules), `satory-devteam:code-health` (milestone review of the code), `satory-devteam:ux-review` (milestone review of the UX of the whole app), `satory-devteam:designer` (the design of the app: directions, mockups, design document),
`satory-devteam:planner` (tasks for answered questions) and `satory-devteam:runner`
(a mechanical executor of the CLI; haiku for quick steps, sonnet for the long ones - build, tests,
deploy - because it has to wait for a Bash call that moved to the background).

The rules are enforced by code (`bin/satory`), not only by the instructions:
- Dev cannot touch the tests;
- QA writes only tests and only adds them; no test can ever disappear. A test from an earlier task may
  be adapted only when the current task's requirements contradict it, with a reason in the task file
  ("QA: adapted tests"); it is recorded in the journal;
- the Reviewer, the UI reviewer and Security are read-only;
- the technical writer touches only documentation;
- `docs/JOURNAL.md` is append-only and the agents have no access to it.

## User interface quality

Projects with a UI get two extra safeguards:
- **A shared UI foundation.** The analyst asks about audience, brand, reference products and density; the
  architect picks a component library (as an ADR) and writes `docs/UI.md` - design tokens, app shell,
  shared components, empty/loading/error states, content rules, viewports and accessibility rules. Task
  T-002 builds that foundation, and every UI task builds on it.
- **A UI reviewer in every round.** While QA tests, `satory-devteam:ui-reviewer` opens the app on
  staging (both only read it, and the findings of both come back to Dev in the same round), takes screenshots at mobile, tablet and desktop widths, runs an axe accessibility scan and
  checks the result against `docs/UI.md`. Blocker/major findings send the task back to Dev. QA also adds
  permanent axe and no-horizontal-scroll e2e tests for every new page.

It is on by default (it runs for projects with a staging environment); `"ui": { "review": false }` in
`.satory/project.json` turns it off, and per task `"ui": false` in the plan skips it.

## Following the progress

**Stopping and going on later.** `/satory-devteam:stop` (or `satory stop`; the build skill runs it when you ask to stop) ends the running
build at its next boundary between two steps: the step that runs now ends and its result is recorded, then the build
stops (`⏹`). `/satory-devteam:build` goes on from the next step: the review, QA, Security (after QA and the UI
review), the whole e2e suite or the documentation (after the whole suite) of the same round, or Dev of the next round
when the round was sent back. `satory stop --cancel` takes it back; a new build clears a stop left from an earlier one.

The CLI writes one line per event to `.satory/run/progress.log` (gitignored): a task starts, a stage of
a round ends with its verdict, a task is done or blocked, new questions, plan and queue changes.
- `/satory-devteam:build` follows the build with a monitor (`satory watch`: the lines of that file, and a
  line when an agent of the build starts or a CLI step has run for 2 minutes) and reports each event in
  the conversation in a short line, while the session is open.
- `satory statusline` turns it into the Claude Code status line, e.g.
  `satory 29/41 · ▶ T-014 r3 · qa 12m + ui 10m · 17:40 ✓ T-014 r3 review: approve · 🧪 e2e 5237/5757 (91%) ·
  AC 93/201 tested (46%) · 9109 tests · ❓3 · 🗂1` (tasks done, the task and round in progress, what runs now
  and for how long - the stage agents, else the CLI step they wait on (⚙), or the planner or a milestone
  review between tasks (`Planning: plan 81 answer(s) 4m`) - the last event, how far a running e2e check is, the acceptance criteria with a test of all of them and the number of tests from the coverage
  register, open questions, queued changes). `/satory-devteam:setup` offers to add it
  to `~/.claude/settings.json` with a refresh every 5 minutes (`refreshInterval`: 300). Claude Code has no default
  timer and a plugin cannot set one, so a line without `refreshInterval` changes only with a new message:
  `satory doctor` notes it and setup offers the 5 minutes; an existing value is kept. Outside a satory project it
  prints nothing. The text is bright cyan;
  `SATORY_STATUSLINE_COLOR` sets another SGR code (e.g. `97` white, `""` for the terminal's own).
- `/satory-devteam:status` shows the last events too.

## Questions for the user

Gaps in the data rules - what the SPEC does not say, what Dev decided on its own, what is defined but not
enforced or not tested - are collected as questions and **never stop the work**. You answer them with
`/satory-devteam:status` whenever it suits you. They come from three places:
- **before the SPEC is approved** - the analyst goes through every entity and editable field (edits
  after records exist, chronology, balances, duplicates, implausible values) and asks you;
- **in every task** - Dev lists the product behaviour it chose without the SPEC (`decision`), the Reviewer
  and QA list the gaps they notice (`question`);
- **after every milestone** - `satory-devteam:auditor` reviews the data rules across everything built so
  far: questions, Dev's decisions to confirm, rules that are not enforced (`fix`) or not tested (`test`).
  Turn it off with `"milestone_review": false` in `.satory/project.json`.

The code is reviewed for reuse the same way. Dev looks for an existing function, component or query
before writing one and extends it rather than copying it; the Reviewer searches the whole code base for
what a change duplicates (a near copy of existing logic is `major`), the efficiency - above all the
database queries (N+1, work done in memory instead of the database, whole entities instead of
projections, tracking on reads, missing indexes, writes without a transaction, unbounded lists), then the
code (streams, async, HTTP clients) and the UI (re-fetches, waterfalls, cache keys) - the naming
(identifiers in English, never another language in Latin letters, one name per concept) and the
robustness (errors, resources, logs, magic values); QA reuses the test helpers. After
every milestone `satory-devteam:code-health` reviews the whole code base for duplicated logic,
inefficient code, naming, dead code and inconsistencies that slipped through, and its findings become one refactoring task (one
subtask per finding, behaviour unchanged) ahead of the work still to do. Turn that off with
`"code_health_review": false`.

The user experience is reviewed as well, not only the conformance to `docs/UI.md`. Dev designs a page
before building it (the user's main question, the presentation chosen and why, in the mini-spec) and
prefers charts, bars, heat strips or cards for comparisons and patterns over wide tables. The UI reviewer
judges each changed page as its user: a page that works but is hard to read or use is `major`, with a
concrete better design that Dev builds in the same task and writes into `docs/UI.md`. After every
milestone of an app with a UI on staging, `satory-devteam:ux-review` walks every page, menu and dialog;
its findings become one improvement task, done without asking (comment if you disagree). It runs in two
passes: the proposals, then a critique as a senior product designer that improves, replaces or drops each
one; both use the session's design skills (e.g. `dataviz`) when available. When finished milestones were never UX-reviewed (a project started with an older plugin), one review
runs by itself at the next boundary; `/satory-devteam:build uxReview=true` asks for one more now. Turn it off with
`"ux_review": false`.

The app is designed as a UX consultant would do it. Once the UI foundation is built (and whenever
`/satory-devteam:design` asks for it), the build runs the design step at a boundary between tasks: an audit of
the running app by usability heuristics and visual quality (`docs/design/AUDIT.md`), 2-3 design directions
as HTML mockups of the dashboard and a detail page (`docs/design/directions/`), a critic's choice of the
strongest (or the user's, with `/satory-devteam:design use <direction>`), every page designed in it
(`docs/design/mockups/`, `docs/design/DESIGN.md`, `docs/UI.md`), a critique and a revision, and the tasks
that build it, ahead of the remaining work. Dev builds each page to its mockup and the UI reviewer checks
it against the mockup. `/satory-devteam:design show` shows the result. Turn it off with
`"design_step": false`.

Nothing the reviews find is lost: the minor and nit findings of the Reviewer and the UI reviewer and the
low/info findings of Security (including its hardening suggestions: headers, CSP, limits, safe
defaults) of every task's passing round are kept in `.satory/run/polish.json` and become one polish task
after the milestone, done without asking. Turn it off with `"polish_task": false`.

Open `critical` questions hold the build at the next milestone boundary: the milestones already started
are finished, but no new one starts until the critical questions are answered, so nothing is built on top
of data rules that may change. The summary of the build says so. Turn it off with
`"critical_questions_gate": false`.

Each item has a severity (`critical` - numbers or data can silently become wrong; `major`; `minor`) and
options with a recommended one. Answers that change the requirements go into the SPEC; those that need
code become tasks automatically: between two tasks (and when it starts) the build runs the read-only
`satory-devteam:planner`, and `satory plan add` puts its tasks ahead of the work that builds on them and
marks the questions `planned` or, when the answer keeps the current behaviour, `resolved`. `/satory-devteam:release` warns about open critical
questions. "Later" postpones an item (`deferred`): it is not counted as open and opens again when a
flaky test fails once more or an agent raises the same item; critical items cannot be postponed. The
register is `.satory/questions.json`, readable as `docs/QUESTIONS.md`; while a task runs,
new items wait in `.satory/run/` and are written on main at the next task finish.

## Requests while the work runs

`/satory-devteam:request` takes anything new from you at any time: a defect you found while trying the
app, a change to something built, a new idea. It runs the analyst first (clarifying questions, the data
rules pass, new or changed acceptance criteria in the SPEC with a version bump), then the architect (fit
with the architecture and ADRs, and where it goes: a fix ahead of everything still to do, an addition to
a task still to do, or tasks in a later or new milestone - you choose, done tasks are never changed).
The request is tracked in the register (`kind: request`).

`main` changes only between two tasks, as in a real team: the task in progress is finished against the
specification it started with, and everything new waits. The request's documents (SPEC, architecture,
ADRs, UI guide) are written on their own branch (`satory queue begin`), and `satory queue add` puts them
together with the plan change into `.satory/run/queue/`. The build applies the queue at the next
boundary between two tasks, in order, before the planner: it merges the branch, then changes the plan
(tasks for a later milestone go after that milestone's tasks). With no task running, on a clean main, it
is applied at once - no restart either way. A change that conflicts with what a task changed stays in
the queue (with the ones after it) and is reported. `task finish` and `task block` refuse to touch main
when it changed while the task ran; running the build again rebases the task and goes on.
`/satory-devteam:status` writes the SPEC changes from your answers the same way.

`docs/PLAN.md` shows where each task comes from in the column **Source**: `plan` (the architect's plan),
`request Q-027` (a request), `M3 review Q-014` (a milestone review), `T-032 Q-033` (found by Dev, the
Reviewer or QA in that task) or `flaky test Q-037`; a task planned before and extended later reads
`plan + request Q-029`. It comes from the question ids in each task's `questions` (and `questions_add`
of an extension). A plan change can also only name them, for any task: `"links": [{"task": "T-034",
"questions": ["Q-029"]}]` (`"extended": true` for an extension). `plan json` returns it as `source`.

## Flaky e2e tests

An e2e check that fails runs only the failed tests once more: for Playwright by default (the same
command with `--last-failed`), otherwise with `commands.e2e_retry` in `.satory/project.json`;
`"e2e_retry": false` there turns it off. The failed tests are read from Playwright's summary, so the
default needs named projects in its config (`[project] › file › title`). If they pass, the check passes and the task goes on; each such test goes to the
register of questions as a `minor` `test` item ("Flaky e2e test: ..."). A test flaky twice is planned
at once - the item is answered "Plan it" automatically and the planner makes a task that stabilises it
(QA makes it wait for the state it checks, Dev fixes a race in the app behind it); the user's "Not needed"
stands. A test flaky 3 times becomes `major` (and reopens if it was dismissed). A real regression fails again and sends the task back as before.
A flaky test that then passes on its first try is not asked about in `/satory-devteam:status` (it may be fixed
or was a passing glitch; the status counts it as `watching`), and after 5 clean runs in a row it disappears from
the register with its history, as if it had never been flaky - unless a task for it is already planned. A failure
starts the count again. `"flaky_clear_after": N` in `.satory/project.json` sets the number of runs, 0 turns it off.
The retry runs only when few tests failed: at most `e2e_retry_max_percent` of the tests in the run
(default 3 %, at least 1 test) - more failures are not flakiness.

Unit tests work the same way, for up to `unit_retry_max` (3) failed tests. The rerun starts at the
failing command - the commands that passed before it do not run again - and that command runs only its
failed tests when the runner can select them: `dotnet test` on the Microsoft.Testing.Platform with
`--filter-method` per test method, Vitest with the failed test files. A filter that selects nothing falls
back to the whole command. `"unit_retry_narrow": false` runs the failing command whole again.

Each command of a check (build, tests, e2e) may run for `command_timeout_minutes` in
`.satory/project.json` (default 90). A command that runs longer is stopped and the check fails with
"timeout after N s" at the end of its log: raise the limit when the e2e suite has grown past it.

### Environments: staging for you, copies for the tests

`staging` is your environment: it is updated with main after every finished task, its data stays, and no
agent and no test uses it. Everything the agents run - QA, the UI review, the task's e2e tests, the whole
suite, the reviews between tasks - runs in the tests' own copy of staging, made from scratch (its own
compose project `<name>-test`, its own database, ports read from the staging compose files as for the
parallel copies: staging's + 100 x a free slot) and removed with its data when it is done; the parallel e2e
shards are more such copies. `satory status` gives `your_env` and the URLs. `"test_copies": false` (or a
staging whose ports cannot be read) keeps the tests on staging itself, as before. A spec file that names
staging's own host port or compose project could reach your data: it does not run, and the `pinned` check
fails until QA makes it read `SATORY_BASE_URL` and `SATORY_COMPOSE_PROJECT`.

Dev checks its changes in the same copy: `satory deploy test` builds the work tree into it and prints its
address and an `export` line; `satory env vars test` (`--shell`: only the export line) gives the copy that runs
now and brings one up from the work tree when none runs - the address is found or made, never assumed. The
copy that runs is also written to `.satory/run/test-env.json` and `test-env.sh`, and `.satory/run/satory` calls
the installed CLI, so an e2e config without `SATORY_BASE_URL` asks it for the copy instead of falling back to
staging. Staging takes main only, between two tasks: `satory deploy staging` during a task, from another branch
or with uncommitted changes goes to the tests' copy (`--force` deploys to staging anyway - your own call).

A separate `preview` can still be set (e.g. when staging is ephemeral):

```json
"environments": {
  "staging": {"url": "http://localhost:8082", "health": "/health", "ephemeral": true, "up": "docker compose -p app-staging … up -d"},
  "preview": {"url": "http://localhost:8081", "health": "/health", "up": "docker compose -p app-preview … up -d",
              "backup": "…copy the data to {dir}/{stamp}…", "restore": "…copy {dir}/{stamp} back…", "keep_backups": 10},
  "prod": {"…": "…"}
}
```

- **preview** is updated with main after every finished task (the image is built once, from main). Its data
  stays: before the update `backup` runs (with `SATORY_PREVIOUS_IMAGE` set, `{stamp}` and `{dir}` =
  `.satory/run/backups/preview` filled in; the last `keep_backups` are kept); when the new image does not
  start or is not healthy, `restore` puts that backup back and the previous image runs again, and the
  progress log says so. No agent and no test uses preview; give it no test API. `satory env status preview`.
- **staging** with `"ephemeral": true` exists only while it is needed: it is created with a fresh database
  for every round of a task (pre-qa), for a review of the running app between two tasks (`satory env ensure
  staging`, the image of main), and removed (`down -v`, or its own `down` command) when the task is done or
  blocked, after a release and when the build ends. Without it staging keeps running as before.
- `env` of staging: more variables for the checks and the tests besides `SATORY_BASE_URL` (e.g.
  `{"MARKET_STUB_URL": "http://localhost:8182"}`), so that test defaults never point anywhere else.
- Ports in order: preview on the familiar port (e.g. 8081), staging on the next (8082), the parallel copies
  after it (`e2e_parallel.ports` base 8082: 8083, 8084 …), the stubs 100 higher (8182, 8183 …). Read from
  the compose files instead: staging on its own ports, the tests' copies on + 100 x a free slot.

### Milestone branches: a CI that publishes main

When a GitHub workflow of the project runs on a push to the main branch and publishes something (an image push,
a registry, a deploy or a release step), satory never commits on main. `"milestone_branches": false` in
`.satory/project.json` keeps the old way; `true` turns it on without such a workflow. The first command that
could commit (a queued change, a task, a hand command) makes the work branch `milestone/next` from main;
the first milestone branch is made from it and takes its place.

- Every milestone gets its own branch, `milestone/<id>`, made from the newest one when its first task starts
  (a `🌿` line). Its tasks start from it and land on it, it is pushed after every task, and staging follows the
  newest branch. That branch is the work branch: the plan, the register of questions, the journal and the queue
  of changes live there.
- When a milestone is finished (nothing of it left to do, its milestone review done and the review's tasks, which
  stay in that milestone, done too), its branch goes to the **acceptance** environment (a `🧪` line with the URL):
  the users test it there while the build goes on with the next milestone on its own branch.
- A fix from the acceptance test is a task of that milestone placed before the work still to do
  (`/satory-devteam:request` does it). It starts from that milestone's branch with the plan and the requirements
  of the work branch copied in, lands on it, the acceptance environment is updated, and the branch is merged
  forward into the later ones. A conflict there (the same lines changed later) is reported and the next task
  waits until it is merged by hand.
- `/satory-devteam:release` takes the oldest finished milestone, and only when the acceptance environment runs
  its last commit (`--untested` overrides): main is merged into it first, the changelog's Unreleased becomes the
  version, and it is merged into main - directly (`--merge direct`, the default) or through a pull request that
  waits for the CI checks (`--merge pr`, needs `gh`) - tagged `vX.Y.Z` and pushed. CI publishes it; nothing is
  deployed locally. The user is asked which way every time.
- main reaches the open milestone branches at every task start (a fix pushed to main by hand, a release commit):
  the plan and the register keep the branch's side, the journal keeps both, and the changelog keeps main's
  released sections with only the branch's own entries under Unreleased.
- `satory acceptance` shows the open milestones, the released ones and what the acceptance environment runs;
  `satory acceptance sync` updates it; `satory status` has the same under `branches`.

```json
"environments": {
  "staging": {"url": "http://localhost:8081", "health": "/health", "up": "docker compose -p app-staging … up -d"},
  "acceptance": {"url": "http://localhost:8082", "health": "/health", "up": "docker compose -p app-acceptance … up -d"}
}
```

### The whole e2e suite in parallel

When the e2e tests share one database on staging, they run one after another, and a large suite takes
more than an hour. So the whole suite runs in shards at once, each against its own copy of staging with
its own database. This is on by default; `"e2e_parallel": false` (or `"workers": 1`) turns it off.

Without `ports` and `env`, the CLI reads them from the staging compose files (the `-f` and `--env-file` of
the staging `up` command): every published host port must come from a variable (its value in the env file,
or its default, is the base), and the URL of staging must use one of them. Each copy gets those ports at
base + 100 x its slot (8081 -> 8181, 8281 …; a slot with a busy port is skipped), `SATORY_BASE_URL` and
`SATORY_COMPOSE_PROJECT` of its own, and the values of the env file that point at a published port (e.g.
the public URL in the links of an email) with its ports. A published port without a variable, or a
container with a fixed `container_name`, keeps the suite in one run; `satory parallel` says why. The
Playwright setup of the command (`npm ci`, `playwright install`) runs once before the shards. Copies left
behind by an interrupted run are removed first. Before the run the spec files are sorted: one that names
staging's own host ports (`localhost:8081`, `"8081"`) or its compose project literally can pass only against
staging itself, so those run there, beside the copies, and the copies share the rest. The ports and the environment can also be set:

```json
"e2e_parallel": {
  "workers": "auto",
  "ports": {"HOST_PORT": 8100, "STUB_HOST_PORT": 8200},
  "env": {"SATORY_BASE_URL": "http://localhost:{HOST_PORT}", "MARKET_STUB_URL": "http://localhost:{STUB_HOST_PORT}"}
}
```

- Each shard `i` (1..N) gets the variables of `ports` as base + `i` (8101, 8102 …): the staging `up`
  command runs with them in its environment and its compose project renamed `<project>-e2e<i>`, with the
  image of staging. The staging compose files must take their host ports from these variables.
  `up` and `down` in `e2e_parallel` replace the derived commands (`{i}` and the port names are filled in).
- The e2e command runs with `--shard=i/N`, its own `--output` and the variables of `env`, where
  `{PORT_NAME}` is that shard's port. The copies are removed (`down -v`) after the run. If they do not
  start, the suite runs the usual way. A few failed tests run once more by name against staging.
- `"workers": "auto"` chooses N: at most half of the CPUs (a shard keeps more than one core busy - the
  browser, the app, the test runner - and an overloaded machine makes timing-dependent tests fail) and
  what the free memory allows (`memory_gb` per shard; by default what the running staging uses, from
  `docker stats`, plus 0.7 GB for the browser, at least 1.5); `max` lowers it. The measuring starts high
  and goes down: the first run uses that ceiling, the second a third of the CPUs; after that the fastest
  measured count (seconds per test) is kept, and one fewer is tried while the fastest is also the fewest
  tried. A count whose run had more than 0.2 % of the tests passing only on the retry (or failing in a run
  with too many failures to run them again) lowers the ceiling below it. Each copy runs Playwright with one
  worker (`--workers=1`, unless the e2e command sets its own): the tests of a copy share its database. The choice uses the 30 latest runs and, for a count none of them
  used, the totals of every run with it, so a count measured slower is not tried again once it has dropped
  out of the latest 30. A number in `workers` is used as it is. `satory parallel` shows
  the choice, the reason and the measured runs; the status line shows a sharded run as `🧪 e2e … ⚡N`.
- Shards are split by test file unless the Playwright config has `fullyParallel: true`; with files of
  very different length the longest file sets the time.

## Cost of a round

Most of the cost of an agent is its number of turns times the size of its context, which every turn sends
again. A round keeps both small without leaving out a check:

- **The SPEC in a fixed format.** A requirement is a heading `### R-001 - Title`, its criteria bullets
  `- **AC-001.1** - ...` under it, a non-functional requirement a bullet `- **NFR-001 - Title.** ...` (or a
  heading) and applies to every task (`spec.cross_cutting_prefixes` in `.satory/project.json`, default
  `NFR`). `satory spec check` checks it (unique ids, every criterion under its requirement, requirements no
  task covers) and writes the model to `.satory/run/requirements.json`; the analyst, a request and the
  answers to questions run it after every change, and the build reports format errors when it starts. The
  digests are built from this model, never from the wording.
- **Context digest.** The CLI writes `.satory/run/context/<task>.md` whenever the work changes (task start,
  after Dev, after QA, after each review; `satory task context <task>` writes it by hand): the full text
  of the requirements the task refers to (its ids from `docs/SPEC.md`, with ranges like "AC-003.8 -
  AC-003.10" and wildcards like "AC-003.*" expanded), the tables of contents of `docs/SPEC.md`,
  `docs/ARCHITECTURE.md`, `docs/UI.md` and `docs/design/DESIGN.md` with line numbers, the ADRs and mockups
  the task names, the files changed on its branch, the agents' notes and the last findings of each check
  (marked when not re-checked since). The parts of the SPEC that apply to every task come with it: a
  section of requirement bullets without requirement headings (the NFRs) in full, and the other sections
  (roles, data, out of scope, assumptions) by name and line. The agents start from it and read the documents by section; the
  documents stay the source of truth.
- **Notes between rounds.** Dev (or DevOps) and QA leave short notes for their next round in
  `.satory/run/notes/<task>-<role>.md`: the key files, the commands that worked, the traps and what is open.
  Each role reads only its own; a fresh start of a task removes them.
- **A register of findings.** The findings of the Reviewer, QA, the UI reviewer and Security go into one
  register per task (`satory finding`, `.satory/run/findings/<task>.json`) with stable ids (F-1, F-2 ...) and
  a status (open, fixed, disputed, dismissed, polish). The digest has the short list (one line each); the
  full record and history of each is in `.satory/run/findings/<task>/<id>.md`. In round > 1 a check gets
  its open findings and verifies each one (`verified`: fixed / open / worse with the new severity /
  dismissed, never a lower severity) instead of reporting it again; a check that leaves a blocking one
  unverified is asked once more, and if it still does not answer, the finding stays open. Dev fixes each one
  or disputes it (`finding_disputes`), and the check that raised it decides. A task goes back while a
  check has a blocking finding open. The non-blocking ones still open at the finish go to the polish task;
  after an interruption or an unblock the open ones are Dev's feedback.
- **Reviews of what changed.** In round > 1 the Reviewer, the UI reviewer and Security look at the changes
  made since their previous review (the UI reviewer also at the pages that use a shared component, token,
  layout, API or text those changes touch); the whole scope is reviewed the first time. The last results
  of the automatic checks (build/lint, the tests after QA, the whole e2e suite) are kept in the state.
- **What sends a task back.** QA fails a task for a defect: a contradiction with an acceptance criterion,
  the SPEC, the mini-spec, `docs/UI.md`, the architecture, an ADR, CLAUDE.md or a clarification, a wrong
  result, a regression, a crash or 5xx, lost data, a security problem or a serious accessibility
  violation. Where the expected outcome is a product decision no source makes, it becomes a question for
  the user instead of a test with QA's own expectation; the Reviewer does the same, while the correctness
  of the implementation keeps its normal severity.
- **Fewer turns.** Every role asks for independent tool calls in one message, related shell commands in
  one call and files read in larger ranges, and never for a skipped check.

## Coverage and the UX register

**Coverage of the acceptance criteria** (`satory coverage`, `.satory/run/coverage.md`): for every criterion
and NFR of the SPEC, the tasks that cover it and the tests that check it, with a status - `tested` (a test
name carries the id: `AC-003.4: ...` in an e2e or Vitest title, `AC003_4_...` in a unit test method),
`claimed` (only a done task's "QA: coverage" names it), `untested` (a done task covers it, no test),
`planned` (a task still to do covers it) or `not_planned`. It is built from the requirements model, the plan,
the task files and the latest test list (`.satory/run/tests.json`, written whenever the tests are listed;
`--refresh` lists them now). QA puts the criterion id in every test name; the digest shows which criteria of
the task already have tests; the milestone audit starts from the untested and claimed ones; `/satory-devteam:status`
shows the counts and the release lists every untested criterion before asking.

**The UX register** (`satory ux`, `.satory/run/ux.md`): the design and usability problems of the app for the
whole project - from the design audit (each problem a line `N. **P-01 [High] Title.** ...` in AUDIT.md, read
by `ux import-audit`) and from the UX reviews - with id, page, severity and status: `open`, `planned` (in a
task: a new task that names the id plans it; `ux link` does it for the tasks already planned), `resolved`
(confirmed by the UI reviewer of that task or a later UX review) or `dismissed` (by the user, `ux dismiss`).
The digest lists the problems a task is to solve; the UI reviewer verifies them (`ux_verified`); a UX review
checks the open ones, never proposes the others again, and its new problems are planned in its improvement
task.

## Tests in a round

A round does not run the whole test suite more than it has to. Dev runs `build` and `lint` and, of `test`,
only the tests of what it changed (filtered to those classes or files), before handing over; a whole test
command only when it changed what most of its tests stand on (the domain rules, a migration, the shared test
setup, the startup, the build files). A two-minute fix took 45 minutes when Dev waited for the whole .NET
suite in every round, which then ran again after QA. `"dev_targeted_tests": false` makes Dev run every `test`
command whole. QA runs only the unit and e2e tests it added or changed and the ones of the code the
task touches. The check after QA runs the unit suite (`test`) - each command only when its part of the code
changed since it last passed in the task or, before that, since main (which passed all of them): a task that
does not touch the DSS service does not run its tests, one that changes only the web app no .NET tests; and
when only documents and tests changed, only the tests that read a changed document (its file name, or the
quoted name of its folder, in the test file) and the changed test files (see below) -, this task's e2e tests plus
the smoke tests, and the spec files of earlier features the task likely affects (for one plain Playwright
command): the specs that open the page of a changed feature (a directory under `features/`, `pages/`,
`Features/` …, also through a shared file its files import) or name a changed file. When 60 % of the specs
or more are affected, the whole suite runs there instead and not again after Security. The whole e2e suite runs once, after Review, QA, UI and Security have passed and before
Docs, so the rounds sent back by QA or the UI reviewer are much shorter. When QA's check passed with the
affected specs, the whole suite after Security leaves out what that check already ran on the same code (the
affected spec files, and the task's own and smoke tests): Security and the UI review change no file, so
those tests would only run twice. Any change of the code since that check runs the whole suite;
`"e2e_whole_skip_covered": false` always runs it whole. A task is never finished without
a green whole suite. If it fails there, the task goes back to Dev and the next round runs the whole suite
already in QA's check, so UI and Security do not review a build with a known regression. For Playwright
with one e2e command, that check runs only the tests that failed (their files, a `--grep` of their exact
titles and the projects they failed in; at most 100, more run the whole suite, and a selection that finds
no test falls back to the whole suite) - minutes instead of the whole suite, which then runs again after
Security as usual. The failed tests are read from Playwright's summary, which names them only when the
config has named projects (`[project] › file › title`); without them the whole suite runs as before. The failing tests go to Dev with the hint to fix the code or, when the task
changes the tested behaviour on purpose, to dispute the test; QA gets them too and decides the disputes in
the same round.

**Tests of earlier features the task changes on purpose** - when QA's check or the whole e2e suite fails only on
tests of earlier features (this task's own tests and the unit tests pass, at most 30 failures, each named), the
round does not go back to Dev at once: QA gets a short pass with the failing tests and decides each by the SPEC and
the task - it adapts a test that pins behaviour the task changes on purpose (under its rules, listed in "QA:
adapted tests" with the reason) and leaves a regression for Dev. `satory step qa-adapt` checks QA's rules and runs
the failed tests again in the round's copy of the app; when they pass, the Reviewer checks the adaptations (a
finding for one that only makes a regression pass or weakens the test sends the round back, for QA), and the round
goes on. Otherwise the round goes to Dev as before, with QA's judgement, and Dev's check of the next round reruns
only the tests that still fail. In AGC-Documents-Signing 59 of 78 rounds that failed on earlier tests went back to
Dev, who may not change a test, only for QA to adapt it a round later. `"qa_adapt_earlier": false` turns it off.

**Unit tests of a part the task did not change, and of documents** - a test command runs in QA's check only when
its part changed since it last passed in the task, or since main before its first pass there (a command
`cd X && …` looks at X/ and the shared files, one without `cd` at every file outside the `cd` folders; a
document - `docs/`, `.satory/`, Markdown, `*.example` - outside X/ never runs a `cd X` command). When only
documents and test files changed for a command, only the test files that name a changed document (its file
name, or every part of its folder quoted: `"deploy"` and `"machine"`; for a `cd X` command only documents under X)
and the changed test files run: `dotnet test` (Microsoft
Testing Platform) with `--filter-class` per class, Vitest with the files; another runner, or a changed test
helper or fixture (a file without tests), runs the whole command, and none found runs nothing. On AGC-Documents-
Signing a guide changed in a task ran 25 minutes of all the .NET tests, the Java tests and the web tests for the
one repository test that reads it; the DSS service's tests ran in 190 of 222 checks without a change of it
(about 9.5 hours). `"test_skip_since_main": false` waits for a first pass in the task; `"test_narrow_documents":
false` runs a command whole when documents or tests changed; `"test_skip_unchanged": false` turns both off.

**A task that changes nothing the running app uses** - only unit tests (the test globs outside the e2e folder),
documents (`docs/`, `.satory/`, Markdown, `*.example`), the CI configuration (`.github/`, plus `e2e_no_runtime_paths` in
`.satory/project.json`) and e2e spec files - runs its own e2e tests, the smoke tests and the spec files it
changed in QA's check, and no whole suite after Security: the app is the one on main, which passed it (four
such tasks in AGC-Documents-Signing waited 43-47 minutes each for 2,800 tests). A change of an e2e helper,
fixture or config runs the whole suite as before, and so does a task whose whole suite failed earlier. It needs
one plain Playwright e2e command with a `cd <folder>`. `"e2e_skip_no_runtime": false` turns it off.

**A task that changes only pages of the web app** - code in feature folders of the web app (`features/`,
`pages/` …), translation keys used only there, and no server code, shared component, style file, asset or route
table - runs the e2e specs of those pages in QA's check (the affected specs) and no whole suite after Security.
Nothing outside the changed features may import a changed file, except the route table and the entry point
(`App`, `router`, `routes`, `main`, `index`); a translation key not found by its name (built at run time) keeps
the whole suite. In a project that builds every page from shared components this rarely applies; where pages
have their own components it saves the 30-40 minutes of the suite. `"e2e_skip_pages_only": false` turns it off.

**From the second round on, Dev's check runs the tests that sent the last round back** before the review: the
failed unit tests of the failing command (filtered as in a retry, below) and, with a tests' copy of staging, the
failed e2e tests (at most 30) in a fresh copy with Dev's code. A failure that is still there comes back in a few
minutes instead of after the review, QA and its half-hour check (`recheck_unit`, `recheck_e2e`). Each recorded
failure runs there once, so a test that is wrong rather than the code costs one short Dev round, not a loop: Dev
disputes it and QA decides in its stage. `"dev_recheck": false` turns it off.

The task's e2e tests are selected by `commands.e2e_task` in `.satory/project.json` (`{task}` becomes the
task id). For Playwright it is derived from `commands.e2e` by appending `--grep "{task}|@smoke"`: QA puts
the task id in every e2e test title and the devops agent tags the smoke test `@smoke`. Set it when that
does not fit, e.g. smoke tests without the tag:

```json
"e2e_task": ["cd e2e && npx playwright test --reporter=line --grep \"{task}|smoke\\.spec\""]
```

With no `e2e_task` and an e2e command that is not a plain Playwright run, the whole suite runs in QA's
check as before.

**Two levels, by default.** With several Playwright projects (widths), every task runs the whole suite only
in the widest one - the project with "desktop" in its name or the largest number, found by listing the
projects once (`playwright test --list`, nothing is installed for it) - and its own e2e tests still run at
every width in QA's check; the end of a milestone runs the whole suite at every width once
(`satory milestone-e2e <milestone>`). What fails only
there becomes one task ahead of the work still to do. Regressions of behaviour show at any width, so they
are still caught by the task that causes them; a layout problem of an older page at another width shows at
the end of the milestone (the UI reviewer checks every width of the pages a task changes). `e2e_quick_projects` in
`.satory/project.json` names other projects (or `commands.e2e_quick` another command); `"e2e_quick_projects":
false` turns the two levels off. With one project, or when no width can be told, every task runs everything.

## Experimental settings

Trial settings live in an `"experimental"` block of `.satory/project.json`. The workflow lists the ones
that are on when it starts; delete the key (or the whole block) to go back to the normal behaviour.
There are none at the moment.

## Installation

```text
/plugin marketplace add SatoryBG/Claude-Helper
/plugin install satory-devteam@satory-claude-helper
/satory-devteam:setup
```

`/satory-devteam:setup` installs the dependencies (Ubuntu/Debian, including WSL2) and checks the machine:

| Needs | Why |
|---|---|
| git, gh (logged in with the `repo` and `workflow` scopes) | branches, commits, pushes, new repos |
| python3 3.10 or newer | the `satory` CLI |
| Docker + Compose | local staging and prod |
| Node.js + npm, Playwright Chromium | e2e tests, QA exploration, the UI reviewer |
| gitleaks, semgrep (optional) | security scans |
| .NET SDK (optional, skip with `--no-dotnet`) | .NET projects |

## Updating

```text
/plugin marketplace update satory-claude-helper
/plugin update satory-devteam@satory-claude-helper
```

The new version is loaded in the next Claude Code session.

The plugin's `.gitattributes` enforces LF line endings (the bash and python scripts break with CRLF). The
CLI is called through `python3`, so it does not depend on the executable bit, which is lost on a Windows
file system.

## Structure

```
.claude-plugin/   plugin.json
skills/           setup, analyst, architect, build, status, release
agents/           dev, devops, reviewer, qa, ui-reviewer, security, docs, auditor, planner, runner
bin/satory        CLI (python3): plan, file guards, checks, journal, merge/push, deploy
workflow/         satory-build.js - the orchestrator (Workflow script)
templates/        SPEC, ARCHITECTURE, UI, ADR, task, project.json, plan.json, CHANGELOG, JOURNAL
scripts/          install-prereqs.sh
```

## In every project

```
docs/SPEC.md            requirements (R-xxx) and acceptance criteria (AC-xxx)
docs/ARCHITECTURE.md    architecture; docs/adr/ - decisions
docs/UI.md              UI guide (projects with a UI)
docs/PLAN.md            generated from .satory/plan.json
docs/tasks/T-xxx.md     task: Dev mini-spec, QA coverage, disputes, clarifications
docs/JOURNAL.md         history of everything (append-only)
docs/QUESTIONS.md       questions for the user (generated from .satory/questions.json)
.satory/project.json    commands for build/test/e2e/security, UI review and deploy
.satory/run/            working files (gitignored): logs, state, captured output of long steps (sh/)
```

## Changelog

- **2.0.4** - the table of the remaining tasks in `/satory-devteam:status` has a "Milestone" column, one row per
  task (never a range), and a line with the remaining tasks per milestone above it: without it the user could not
  see how the work is spread over the milestones.
- **2.0.3** - the parts of a large output are cut between two records (after a `},` that a `{` follows), never
  inside a word: a runner given a part that ended in the middle of a title completed it, the cksum failed three times
  and the build stopped.
- **2.0.2** - a large output of a build step (over 20 KB) reaches the workflow in framed parts checked by their
  cksum (`satory wait <id> --part N`): Claude Code moves a long Bash result into a file, and the runner returned the
  preview's note in place of the data - at 243 tasks `plan json --brief` came back with no task list and the build
  stopped after a finished task (AGC-Documents-Signing, after T-243).
- **2.0.1** - the documentation check accepts a changelog entry that names the task and was added earlier in the
  task (Dev often writes it in a round): before, the writer found nothing to add, the check saw no change in its own
  step and sent it again for nothing (AGC-Documents-Signing T-170, T-171).
- **2.0.0** - milestone branches for a project whose CI publishes production from main (detected from its GitHub
  workflows; `milestone_branches` turns it on or off). Each milestone is built on its own branch, a finished one
  goes to the new `acceptance` environment for the users' test while the next milestone goes on, fixes from that
  test run on the tested milestone's branch and are merged forward, and `satory release` merges the accepted
  milestone into main (directly or through a pull request that waits for CI) with its tag, without a local prod.
  A task keeps the milestone it started in (blocked and resumed too); a milestone being released takes no new
  task; the acceptance environment's state is written only after a healthy start.
  In AGC-Documents-Signing every finished task went straight to production through main. A major version: the
  build no longer commits to main in such a project, and the release works differently there.
- **1.10.18** - one version at a time. A build moves to a newer satory by itself: at each boundary between two tasks
  it asks `satory version --boundary` and, when Claude Code has a newer one installed, stops there (`upgrade` in its
  result) for the orchestrator to start it again with the new version. Until then, a command run by hand that
  changes the project's data (the plan, the questions, the queue, a task) runs with the build's own CLI (its steps
  record it in `.satory/run/build.json`): the build never meets data in a format it does not know. In
  AGC-Documents-Signing a 1.10.16 build would have stopped on a `dropped` status written by 1.10.17. A status the
  version does not know is now skipped with a warning in `plan json` instead of failing the plan. And a whole e2e
  run at every width drops the regression tasks of earlier runs not started yet (to do or blocked): it ran every
  test again, so a test that still fails is in its own task - the empty task of the M7 run stayed beside the M8 one.
- **1.10.17** - a task that is no longer needed can be dropped: `satory task drop T-NNN --note-stdin` with the reason
  (a task to do or a blocked one, on a clean main, none of the tasks still to do depending on it). It stays in
  `.satory/plan.json` and `docs/PLAN.md` for the record ("🗑 dropped" with the reason and the date); `plan json`
  leaves it out, so the build never takes it or waits for it, and the counts (`x/y tasks done`, the status line,
  the coverage, `spec check`) leave it out too. Before, a superseded task could only stay blocked for ever.
- **1.10.16** - a task unblocked while the build runs is taken again in the same run (`task unblock` marks it, the
  build compares the mark with the one it took the task with); before, it waited for the next run. And satory
  deletes the whole test files the user let go (`question allow-removal` with an exact path) itself, before Dev's
  checks: the permission classifier of Claude Code refuses an agent's `rm` of a test file as destructive, so the
  build failed and the task was blocked. Lines inside approved files (a glob) stay with QA.
- **1.10.15** - tests the user lets go with the code they test: `satory question allow-removal Q-NNN --paths <files or
  test names>` records it on an answered question. The task that solves that question (and only it) may delete or
  shorten exactly those test files - Dev too, so the solution still builds without the removed code - and their
  tests may disappear; every other test stays protected by the append-only rule. The planner gets the list with
  the answer. Before, removing dead code with its tests (a flag nothing reads) could not pass the checks.
- **1.10.14** - a milestone's e2e run at every width has its own time limit, `milestone_e2e_timeout_minutes` (by
  default 300, at least twice `command_timeout_minutes`), and the build waits for it that long. A run that runs out of
  time without a failed test plans no regression task, only a warning: in AGC-Documents-Signing the 150-minute limit
  stopped the M7 run at 89% on a loaded machine and planned a task with 0 failing tests.
- **1.10.13** - a milestone's e2e run at every width is kept with the commit it tested; when the review runs again
  (it was stopped, paused or cut off before its end) and main changed since only in documents and `.satory/`, the
  run is reused instead of repeated (about 2 hours in AGC-Documents-Signing), and its regression task is not
  planned twice.
- **1.10.12** - QA may shorten a test file of an earlier task when it only replaces a local copy of a helper (a
  function, an arrow function, a nested class such as a test host) with the shared one: no test declaration is
  removed, every removed assertion belongs to the removed definition and the helper is still called in the file.
  It is listed in "QA: adapted tests" as `shared helper: <name> from <file>`. Before, the append-only rule restored
  every such file, so code health tasks could not remove duplicated test helpers.
- **1.10.11** - an e2e retry runs the failed tests by their names (files, `--grep` of the titles, their projects)
  and `--last-failed` only when they cannot be named: a milestone's every-width run found no `.last-run.json`, and
  its rerun of 8 failed tests ran all 9328 tests one after another (about 3 hours). `commands.e2e_retry` still decides.
- **1.10.10** - `/satory-devteam:status` lists the blocked tasks last in its table of the remaining tasks (after the
  one in progress and those to do): they do not run in the coming rounds.
- **1.10.9** - the work-tree snapshot that decides which test commands run starts from HEAD's entries: into an empty
  index, `git add` with `core.fileMode=false` recorded every file as 100644, so each executable file (`mvnw`, the
  scripts) differed from main and the 1.10.4 rule ran the DSS service's tests in tasks that did not touch it.
- **1.10.8** - the build no longer stops on a passed check whose output its runner could not copy: with
  `SATORY_RELAY=1`, which the workflow sets for every step, the CLI leaves the timings out of its output and puts no
  `"` or `\` inside strings (QA's notes and test titles broke the escapes of an 8 KB output in every copy, and the
  build stopped after "no result" although the check had passed); `step qa-adapt` finds the exact titles in its state.
- **1.10.7** - the unit tests of documents are narrower: a `cd X` test command looks only at documents under X, and
  a test reads the folder of a document only when it names every part of its path (a mockup script under
  `docs/design/.../pages/` ran all the Java tests, whose JSON has a "pages" key).
- **1.10.6** - a round resumed at Security or at the documentation (the resume points of 1.10.2) no longer runs the
  code review again on the code it already approved.
- **1.10.5** - tests of earlier features the task changes on purpose are adapted in the same round: when QA's check
  or the whole e2e suite fails only on them, QA gets a short pass, adapts those that pin behaviour the task changes
  on purpose (a regression stays for Dev), `step qa-adapt` reruns the failed tests, and the Reviewer checks the
  adaptations; the round goes on when they pass. `"qa_adapt_earlier": false` turns it off.
- **1.10.4** - unit tests of a part the task did not change and of documents: in QA's check a test command runs
  only when its part changed since it last passed in the task or, before that, since main; a Markdown or
  `*.example` file outside a `cd X` command's folder does not run it; when only documents and tests changed,
  only the tests that read a changed document and the changed tests run (`--filter-class` for `dotnet test`,
  the files for Vitest). A `*.example` template counts as a document for the e2e rule too (a task that changed
  a guide and `.env.example` waited for the whole e2e suite). `"test_skip_since_main": false` and
  `"test_narrow_documents": false` turn the parts off.
- **1.10.3** - `/satory-devteam:stop [cancel]`: the command for `satory stop` - the running build stops after the step
  that runs now and goes on from the next step with `/satory-devteam:build`; `cancel` takes it back.

- **1.10.2** - `satory stop`: the build stops after the step that runs now, with its result recorded, and goes on
  from the next step later (it was stopped with TaskStop, which cut the running step and redid it). Two new resume
  points: after QA and the UI review passed (goes on with Security) and after the whole e2e suite passed (goes on
  with the documentation); a round sent back stops before its Dev starts. The build skill uses it when the user asks
  to stop.

- **1.10.1** - A task that changes only pages of the web app (feature folders, texts used only there; no server,
  shared component, style, asset or route table, and no importer outside the changed features but the route table)
  runs the e2e specs of those pages in QA's check and no whole suite after Security. Opt-out:
  `"e2e_skip_pages_only": false`.

- **1.10.0** - Shorter rounds and fewer tokens, from the times of 7,378 agents and checks in AGC-Documents-Signing
  (the tests are half of a round's time: 11 minutes of unit tests, 20 of affected e2e specs, 30-40 of the rest of
  the suite).
  - **No whole e2e suite for a task that changes nothing the running app uses** (unit tests, documents, CI, e2e
    spec files): its own e2e tests, the smoke tests and the changed spec files run in QA's check instead - about
    45 minutes per such task. Opt-out: `"e2e_skip_no_runtime": false`; more such paths: `e2e_no_runtime_paths`.
  - **Dev's check reruns the tests that sent the last round back** (unit tests by name, e2e tests in a fresh
    copy), once per failure, before the review: of 8 rounds QA sent back in four days, at least 3 failed on tests
    that a few-minute rerun would have caught before a 40-50 minute cycle. Opt-out: `"dev_recheck": false`.
  - **The build's runner relays less**: `plan json --brief` (no source, and a done task of a fully reviewed
    milestone only as id, milestone, ui and status: 37 KB -> 14 KB) and `question list --open --count` (the
    counts only, for the gate on critical questions: 59 KB -> 130 bytes). Over the project these two calls had cost
    7.4 million output tokens.

- **1.9.32** - The usage pause keeps the user's "continue": the account reports the same reset of a limit with a
  different fraction of a second (09:59:59.77, then 10:00:00.29), and the exact comparison took it for a new window
  and asked again at every step. Reset times within 10 minutes are the same window now.
- **1.9.31** - `satory status` reports `stages`: how many stages of the tasks have run - Dev, DevOps, the review, QA,
  UI, Security, e2e, Docs - each with how many passed and how many were sent back or failed, and the total. A small
  register `.satory/run/stages.json` counts every stage as it ends; without it the count starts from what
  progress.log still holds (`partial`). `/satory-devteam:status` shows it under the tasks.
- **1.9.30** - The automatic task that makes a slow unit test command faster needs both signals now: real growth
  (the time of one test 2x the fastest of the last 20 runs, or 3x the reference after the last speed task) AND idle
  cores (under 30% of them, when measured). Idle cores alone no longer plan it: a suite bound by start-up and JIT shows
  the same low share with nothing to gain - two such tasks cost 5-6 hours each for 0-2.5 minutes. The saving that
  must pay the task back is what the growth lost (back to the fastest time per test), no longer an estimate from the
  idle cores. Growth without a CPU measurement still plans it; `test_speed_task_minutes` works as before.
- **1.9.29** - `satory queue add` checks the plan change (against the plan and the changes already waiting) before it
  commits the documents and removes the worktree: on an error nothing is committed and the worktree stays, to fix and
  add again (before, a wrong `resolved` id cost the worktree). Run from inside a queue worktree (cwd or `--project`),
  `queue` and `question` use the main checkout's queue and register, not the worktree's copy of `.satory`, which has
  neither the waiting changes nor the answers not yet written to main. `resolved` accepts `{"id", "reason"}`, `note`
  for `reason` and a bare id; any other shape is a clear error. The request skill documents the format.
- **1.9.28** - `satory disk` no longer offers `wsl --manage <distribution> --set-sparse true`: since WSL 2.5 it is
  refused for possible data corruption unless `--allow-unsafe` is added, and `.wslconfig` `[experimental]
  sparseVhd=true` makes only new disks sparse. The steps are compacting with diskpart or `Optimize-VHD`; the sparse
  VHD is named as experimental and not recommended.
- **1.9.27** - Docker disk space is cleaned after every finished task. In AGC-Documents-Signing 1,164 old images
  and about 52 GB of anonymous volumes had piled up. After the deploy of a finished task the CLI removes the
  project's own images that no container uses (the images of the environments, their previous images and their
  `-worker`/`-dss` variants are kept), dangling images, build cache older than 3 days and anonymous volumes no
  container uses, and reports it in a `🧹` line with the space freed. From 10 GB freed (`disk_hint_gb`) in WSL the
  line says that the virtual disk does not shrink by itself. New `satory disk`: what takes space (Docker, the npm,
  pip, NuGet, Playwright and apt caches) and the steps for the user - cleaning the caches, `fstrim`, and compacting
  the VHDX with diskpart at the path found in the Windows registry for this distribution (or Docker Desktop's
  disk); `satory disk --clean` runs the Docker cleanup now.
  Opt-out: `"docker_cleanup": false`.
- **1.9.26** - Fix: the cases of a parameterised test whose data QA adapted in an earlier round of the task
  (the file listed in "QA: adapted tests") are no longer counted as deleted tests in a later round that does not
  change the file again. In AGC-Documents-Signing QA adapted a theory in round 2 to the new behaviour of the task;
  in round 4 the guard saw the two old case names as missing and restored QA's work twice - QA could not put the
  old cases back without breaking the test, so the third attempt would have blocked the task.
- **1.9.25** - A finding whose fix is in a test goes on to QA instead of back to Dev, and keeps its real
  severity. The Reviewer marks each finding with who fixes it (`owner`: `qa` when the fix is in a test or a test
  helper, which only QA may change). When the only blocking findings of a review are for QA, the task goes on to
  QA, which fixes them in its stage; right after QA the Reviewer verifies those fixes in a short pass (only
  `verified`). One not accepted ends the round and comes back to QA in the next one. Dev sees the findings for QA
  in its feedback, marked `[for QA]`, but not as its work. Replaces the 1.9.24 workaround (a test that waits a
  fixed time reported as `minor` "For QA:"), which lowered the severity only so the task would reach QA. Opt-out:
  `"review_qa_route": false` (such findings block as any other).
- **1.9.24** - Fix of 1.9.22: a test that waits a fixed time no longer sends the task back to Dev. The Reviewer
  flagged it as `major`, but tests are QA's and Dev may not change them, so the task bounced between Dev and the
  Reviewer (three times in AGC-Documents-Signing). It is now a `minor` finding titled "For QA:", and QA fixes
  such findings in its round. Also: one flaky unit test is one item - Vitest's bare duration ("455ms") is stripped
  from the name, and a name with the test file and describe path in front is matched with the same test without
  them (one test was asked about twice).
- **1.9.23** - The deployment document keeps up with the code. When the project has one (`deployment_doc`, by
  default `docs/DEPLOYMENT.md` once it exists), the check after Docs also requires it to mention every setting of
  the deploy env files (`KEY=` in `deploy/**/*.env`, `.env.example`) and every secret of the compose files, as it
  requires the CHANGELOG entry: the technical writer is told which names are missing and gets one more attempt. The
  writer's rules say to describe each new setting, secret, service, port, volume or server step there (what it is
  for, its value or how to create it, which service uses it, how to change it, what to check). The person who
  installs and updates the server reads only that document, so a parameter that lives only in a compose file is
  found by nobody (asked for in AGC-Documents-Signing with its continuous deployment to the organisation's
  server). Opt-out: `"deployment_doc": false`.
- **1.9.22** - The speed task of 1.9.21 is planned on relative signals, not on a fixed number of minutes (30
  minutes are too much for one project and too little for another), and slow tests are caught before they pile up.
  - **When a unit test command counts as slow**, any of: the time of one test (the run's time over the number of
    tests it reports) is 2x the fastest of its last 20 runs - a sudden slowdown, not just more tests; or 3x the
    reference set after the last speed task - a slow creep the window would absorb; or the test processes used
    less than 30% of the cores - they mostly wait (sleeps, timeouts, one class after another), a defect however
    slowly it grew. The CPU time of each command is now measured. In AGC-Documents-Signing the .NET tests went
    from 137 to 80 tests a minute in three days with 2.6 of 14 cores busy.
  - **Only when it pays back**: the saving per run x 2 runs per task still to do must exceed the task's cost (4
    hours, `test_speed_task_hours`), so a project near its end gets no such task.
  - **After the task is done the references start again** from its first 3 runs: a task that did not help is not
    planned again and again; the next one comes only when the suite slows down again.
  - `test_speed_task_minutes` still sets a fixed limit for a project that wants one; `"test_speed_task": false`
    turns it off.
  - **The Reviewer flags tests that wait for time** (`Task.Delay`, `Thread.Sleep`, `waitForTimeout`, sleeps)
    instead of a state, as major - each adds its seconds to every run for good.
  - **The code health review also reads the test suites**: sleeps and slow setups of tests become items of the
    refactoring task (QA's work, the checks unchanged); tests that look unneeded - duplicate checks, removed
    behaviour, something temporary - become questions for the user, never part of the task, since many projects
    never delete a test.
- **1.9.21** - Three fixes from AGC-Documents-Signing.
  - **A round that changed only documents does not run the whole e2e suite again.** When the work tree differs
    from the one on which the whole suite last passed only in documents (`docs/`, `.satory/`, Markdown outside
    the tests) and the suite has not failed since, QA's check skips it and says so (T-090 r4 changed one line of
    its mini-spec and waited 36 minutes for the 2,801 tests that had passed in r3). The unit tests already skipped
    such rounds. Opt-out: `"e2e_skip_docs_only": false`.
  - **Parameterised tests whose data is generated at run time are not "deleted".** A case carries its data in
    its name, so a theory over generated keys has new names in every run and the add-only rule saw 17 deleted
    tests and blocked T-038 after three rounds. A missing case no longer counts while its test method has at
    least as many cases as in the largest earlier listing (kept per method, since the union of names grows with
    every run); fewer cases, or a missing plain test, still break the rule.
  - **A slow unit test command plans a task that makes it faster**, once: a whole passing run longer than 30
    minutes or twice its fastest run becomes an automatically answered item, and the planner makes one task of it
    on the test infrastructure only (QA's work: measure the slowest classes, remove real-time waits, share setup,
    split large classes, raise parallelism; the checks unchanged, no test deleted, 3 clean runs, times before and
    after). In AGC-Documents-Signing such a task took 5 hours and brought the .NET tests from 50-57 to 15 minutes,
    paid back after about 4 tasks. A dismissed item stays dismissed. Opt-out: `"test_speed_task": false`;
    `"test_speed_task_minutes"` and `"test_speed_task_growth"` set the thresholds.
- **1.9.20** - A file's layout no longer stops a task. Before the build/lint gate of Dev and before the checks after
  QA, satory runs the project's formatters on the files the task changed: `commands.format` when set, else Prettier
  (`--write`) in every directory whose package.json has it and the lint's `dotnet format ... --verify-no-changes`
  without the flag, on the changed C# files. It runs after the guard, so a test file of QA that only the formatter
  touched is not Dev's change. The formatted files are named in the journal and the progress (`🧹`).
  (In financials-helper QA added a test file with lines Prettier wraps; QA's checks run no lint, Dev's lint failed on
  it twice, Dev may not touch tests, and the task was blocked on a question about line wrapping.) Opt-out:
  `"auto_format": false` in `.satory/project.json`.
- **1.9.19** - Fix of 1.9.16: an overloaded e2e run in one copy whose serial rerun still had failing tests crashed
  the CLI (KeyError 'seconds' while recording the parallel measurement, which exists only for the copies). In
  AGC-Documents-Signing the end-of-milestone run at every width hit it: 6 real failures at 375 and 768 px were lost
  and the review planned a regressions task with no tests and "Log: undefined". The measurement is now recorded
  only when there is one, the failed tests come back, and a milestone e2e step that fails without naming a test or
  a log no longer plans an empty task (it says so instead).
- **1.9.18** - A blocked task no longer holds back the review of its milestone. The milestone review (the data
  rules audit, the e2e suite at every width, the code health review and the polish task) waited until every task of
  the milestone was done, so one blocked task kept it from ever running (in AGC-Documents-Signing an optional task,
  blocked for days, kept a 34-task milestone unreviewed, and an external review later found the duplicated code and
  the 1,300-1,600-line files the code health review would have turned into a task). Now a milestone is reviewed when
  none of its tasks is still to do or in progress and at least one is done; the progress says which blocked tasks
  were left out. Opt-out: `"milestone_review_wait_blocked": true` in `.satory/project.json`.
- **1.9.17** - A logged-out session stops the build at once. When the session needs `/login` (or the API answers
  401/403, a usage limit is reached, the network is down), every agent dies without a result: the build treated
  each as a single cut-off agent, ran Dev once more, tried to block the task and to remove the copies, and waited
  20 times for each of those steps (in AGC-Documents-Signing 86 agent calls in 7 minutes, ending in a stop that
  left the task in progress anyway). Now 3 agents in a row without a result stop the build: nothing is blocked, the
  cleanup that needs agents is skipped, the result names `/login`, and `/satory-devteam:build` resumes the task from
  its branch. Opt-out: `"api_stop_after": 0` in `.satory/project.json` (or another number of agents).
- **1.9.16** - The rerun of e2e tests that an overloaded machine made time out really runs them one after
  another. It said "one after another" but kept the parallelism of the e2e command: the copies' rerun used
  Playwright's default workers, and in one copy the rerun was the same command with `--last-failed`, so an
  explicit `--workers=14` overloaded the rerun as well. Now the rerun drops any `--workers`/`-j` of the command
  (quoted arguments such as a `--grep` of titles stay as they are) and runs `--workers=1`. Overload is also
  recognised in one copy: at least 5 failed tests, half or more of the failure reports timeouts. Such a run is
  rerun one after another even above `e2e_retry_max_percent`, and the tests that then pass are not registered
  as flaky - the machine was. (In AGC-Documents-Signing, 1 copy x 14 workers on 14 cores made the axe check of
  a heavy page take 28 s instead of 4 against a 30 s limit: the rerun with 14 workers failed again, a task lost
  two rounds and was blocked, the next one failed QA four times, and 12 tests went to the register as flaky.)
- **1.9.15** - Findings are written in the project's documentation language as that language is written. The
  titles, issues and fixes of the Reviewer, QA, the UI reviewer and Security, the questions and the titles of the
  planned tasks are in the documentation language - any language - in its own alphabet and spelling, never
  transliterated into another one (in AGC-Documents-Signing the UI reviewer wrote Bulgarian findings in Latin
  letters, "Fokusat se gubi..."). Identifiers, code and quoted texts stay as they are. Always on: it only states
  what the documentation language means.
- **1.9.14** - External systems are checked against the real thing, not only their documentation. When a
  vendor's documentation is unclear or contradicts itself, Dev first looks for decisive evidence (sample code,
  SDK, release notes, the installed software: its local API, logs and own code), then tests the variants
  automatically with a probe against a local install, sandbox or test account (never production, never anything
  that waits for a person). Only what needs a person (a card, a PIN, the user's account) becomes a new question
  kind `verify`: exact 2-3 minute steps with the confirming and the refuting result, asked as "It works" / "It
  fails" - never "which reading is right", which the user cannot know either. The mini-spec records the evidence
  or the mark "unconfirmed against the real system"; QA's fake of the system implements the same behaviour,
  refuses the wrong variants like the real one and carries the same mark; the Reviewer flags external behaviour
  without evidence; the planner resolves "It works" and plans "It fails" as one fix of the code, the fake and the
  docs. (In AGC-Documents-Signing the site signature for B-Trust BISS followed the example of the vendor
  specification, whose text says otherwise; a fake built from the same reading passed every test and the real
  BISS refused it ten days later.) Opt-out: `"verify_external": false` in `.satory/project.json`.
- **1.9.13** - Each parallel e2e copy runs Playwright with one worker again. 1.7.9 divided half of the CPUs
  between the copies (`--workers=cpus/2/N`), which only gave one worker when there were as many copies as half
  of the CPUs: with fewer copies several workers shared one copy's database and reset it under each other (in
  financials-helper, 16 CPUs and 2 copies: 4 workers per copy, 300-900 of 3,500 tests failing with 404s and
  duplicates, never on the retry one after another). The copies are the parallelism, as the section on the
  parallel suite describes; `pw_workers` is gone. The measuring of the copy count starts high and goes down:
  half of the CPUs (or what the memory allows), then a third, then one fewer while fewer is faster - instead of
  a quarter, one run as a baseline and two more upwards. A run with too many failures to run them again by name
  counts as contention, so the next runs use fewer copies.
- **1.9.12** - A request in the queue is neither planned twice nor dropped. The planner no longer sees the answered
  questions whose tasks a waiting queued change brings (a request queued while a task ran), and a queued change
  drops its tasks as already planned only when a task of the plan names the question - not when the question was
  closed without a task. A request that waited on a merge conflict had its question closed by the planner, and the
  queue then dropped both of its tasks without a word.
- **1.9.11** - Setup no longer writes a refresh into an existing status line on its own (1.9.10 did): an existing
  `refreshInterval` is kept, and a satory line without one gets an offer of the default 5 minutes, written only on
  yes. Claude Code has no default timer and a plugin cannot set one (a plugin's `settings.json` takes only `agent`
  and `subagentStatusLine`), so the refresh has to be in the user's settings. The `satory doctor` note stays.
- **1.9.10** - The status line refreshes every 5 minutes by default also when it was added without a refresh (by
  a version before 1.7.20, or by hand): `/satory-devteam:setup` sets `"refreshInterval": 300` on the satory line
  without asking, and `satory doctor` notes a satory line without a refresh (new `statusline` field:
  `satory`, `refresh`). `refresh=0` still turns the timer off.
- **1.9.9** - A flaky test is forgotten after 5 clean runs in a row: its item disappears from the register with its
  history, so an old glitch does not add up with a new one into "flaky twice" and a needless task
  (`"flaky_clear_after"`, 0 off). One that passed cleanly since it failed is not asked about in the status
  (`watching`). While the user answers questions in `/satory-devteam:status` (`question session begin|end`), the
  build waits at the next boundary before it plans the answers and starts the next task (`question wait`): a
  planning in the middle of the answers took only part of them, and the rest could become a second task.
- **1.9.8** - Every agent of the build is told that the user request the harness relays to it is the message that
  started or restarted the build, addressed to the orchestrator, and not an instruction for its work. A build
  relaunched in the turn of "stop it now" had Dev stop at once and block its task. The build skill says not to
  relaunch an older workflow in the turn of such a message.
- **1.9.7** - Dev runs only the tests of what it changed (filtered to those classes or files), not the whole `test`
  commands: the whole unit suite runs anyway in the check after QA of the same round. A whole command only when the
  change touches what most of its tests stand on (domain rules, a migration or the database model, the shared test
  setup, the startup, a shared helper, the build files). A two-minute focus fix took 45 minutes when Dev waited for
  the 22-28-minute .NET suite in every round. `"dev_targeted_tests": false` restores the whole run.
- **1.9.6** - Less work twice in the checks of a round. The whole e2e suite after Security leaves out what QA's
  check ran on the same code (the affected spec files, the task's own and the smoke tests); any change of the code
  since then runs it whole, `"e2e_whole_skip_covered": false` always does (T-054 ran 1592 tests twice, about 22
  minutes). A unit retry starts at the failing command and runs only its failed tests when the runner can select
  them (`dotnet test` on the Microsoft.Testing.Platform with `--filter-method`, Vitest with the files), falling back
  to the whole command when the filter selects nothing; `"unit_retry_narrow": false` turns it off (one flaky .NET
  test cost a second 28-minute run). The choice of parallel e2e copies keeps the totals of every count ever
  measured, so a count measured slower is not tried again once it drops out of the latest 30 runs (3 copies came
  back after 30 runs of 1: 3 minutes slower and 5 tests failing only there). A sharded run says what it runs (the
  affected specs, the whole suite or the rest of it), not always "whole e2e suite". QA's rule on earlier tests also
  covers the shared frame: a task that adds a navigation link or a menu entry has QA look for tests that count or
  list those (a header test expected exactly four links).
- **1.9.5** - QA looks for the earlier tests a task changes on purpose in its first round: it lists what the task
  changes in behaviour that earlier features already had (an element that appears or disappears, a text, a status,
  an answer, a rule), searches the earlier tests for it - also for assertions that something is absent - and adapts
  those the requirements change, instead of finding them a round later in the whole suite. A static search of the
  diff for such tests was tried first and found nothing useful: the button a task adds already existed elsewhere.

- **1.9.4** - the e2e progress in the status line no longer goes past 100%: Playwright counts the retries of
  failed tests on top of the total (`2582/2565 (101%)`), now shown apart as `2565/2565 (100%) · 17 retried`.

- **1.9.3** - the status line leaves out the coverage of the acceptance criteria (`AC 140/212 tested (66%) ·
  11788 tests`): most of the untested ones belong to tasks not built yet, so the number said little while it took
  room. `/satory-devteam:status` still reports it; `"statusline_coverage": true` in `.satory/project.json` brings it
  back to the line.

- **1.9.2** - the status line names the part of a long step that runs now: `⚙ checks qa 56m › whole e2e 23m`
  (or `› unit tests`, `› e2e (task)`, `› e2e rerun`, `› test copy up`, `› scanners` ...). The checks after QA run
  the unit tests, the task's e2e and the whole suite in turn, and the line said only "checks qa" for an hour.

- **1.9.1** - the question at the end of `/satory-devteam:status` is a single choice (one click): only the
  overview, the questions, the blocked tasks, or both. It was a multiple choice that needed a second screen to
  submit, although the options exclude each other.

- **1.9.0** - the build asks before it runs out of the Claude account's limits. When the 5-hour session or the week
  reaches 95% (`"usage_pause_at"` in `.satory/project.json`; `false` turns it off), the build stops at the next
  boundary of a stage - the start of a task, after Dev's checks, after the review, before Security, between tasks -
  and waits for the user's decision, which the build skill asks for: stop (the build ends cleanly and goes on from
  there next time), continue (asked again 3 points higher) or wait for the reset (it goes on by itself when the
  limit resets, as it also does when the user does not answer). A limit used up in the middle of a step had left
  the build hanging for a day with an agent cut off halfway. New: `satory usage [status]`, `satory usage decide
  stop|continue|wait`; the summary of the build has `stopped_on_usage`.

- **1.8.9** - a spec file that names staging only where it cannot reach it runs again: in a comment, in a test's
  title, in a regular expression or in a negative assertion (`.not.toMatch(/localhost:8081/)`). A test that
  checks that nothing uses staging has to name it, and the `pinned` check kept it from running. A real use -
  `goto`, a request, a compose project, a base address - is still caught.

- **1.8.8** - a limit at 90% or more is marked next to its value: `[D: 92%⚠; W: 80%]`.

- **1.8.7** - the usage in the watch comes first, as `[D: 9%; W: 80%] 11:17 ▷ dev T-071 r1 started`
  (D: the 5-hour session, W: the week).

- **1.8.6** - `satory watch` adds the Claude account's usage, as `/usage` shows it, after each batch of events:
  `· usage 5h 9% · 7d 80%⚠` (the 5-hour session and the week; ⚠ from 80%). It is read with Claude Code's own
  login and cached for two minutes; where the login cannot be read the watch goes on without it.
  `"usage_in_watch": false` in `.satory/project.json` turns it off.

- **1.8.5** - the status line shows the last event in short: what happened, not its details -
  `❓+4 from dev T-023 r1` instead of the four question ids, `⚡ T-023 r2: whole e2e (88/127 affected)`,
  `✓ T-023 done in 2 round(s) · 43/68`, a blocked task or a plan step without its explanation. The full lines
  stay in the progress log and in `satory watch`.

- **1.8.4** - fewer rounds and a smaller e2e suite. Dev checks its work as the Reviewer will before it returns:
  the mini-spec against the code point by point, and every new rule against the code that already computes it
  (in one project the Reviewer sent back the first round of 5 of 7 tasks, for exactly these two). QA tests
  each point at the cheapest level that proves it - rules, calculations, errors and their texts in unit and
  API tests, e2e only for what a browser shows - and puts a test for a later round's defect next to its
  criterion, not into a new "round N" file (the suite had grown by about 100 e2e tests per task). After a
  milestone of at most 3 tasks, its small improvements join the refactoring task as subtasks instead of a
  task of their own: one cycle less (after a milestone of two tasks the reviews had added three).

- **1.8.3** - the questions of the agents are recorded again. Since the notes moved into the runner's prompt
  (1.7.16), `question add` and `polish add` still read only stdin, which was empty: every decision of Dev,
  every question of the Reviewer and QA was dropped without an error (one project lost them for six tasks).
  Both read the note from the prompt now, and the build logs a warning when a list of questions comes back
  with nothing added, skipped or reopened.

- **1.8.2** - the step that brings the app up for QA is named for where it runs: `test copy T-023 r2` in the
  progress, the status line and a blocked task's reason, not `staging` - the user's staging is never touched
  there. A project without copies still says `staging`. `satory plan json` gives `test_copies`.

- **1.8.1** - parallel unit and integration tests are the default for every project and every task, not only a
  hint: DevOps sets them up so from the start (one fixture for the shared containers, a database per class, the
  threads capped at half the cores, one serial collection for the few tests that change the whole process),
  the architect writes it into the test strategy, QA keeps every new test that way and moves an existing setup
  that serialises the classes over in the same task (test infrastructure only, assertions untouched, three
  green runs in a row), and the code health review at the end of a milestone looks for tests that wait for
  each other. `"tests_parallel": false` in `.satory/project.json` turns it off.

- **1.8.0** - your staging is yours alone, the checks are faster and a slower check is reported.
  - **Dev no longer uses your staging.** QA and the UI review moved to the tests' copies in 1.7.14, but Dev kept
    the old rule "use the staging app" and its notes from earlier tasks: it deployed its unfinished work tree to
    staging (a migration of an unfinished task broke the next deploy) and its e2e runs left over a thousand
    processes there. Dev now gets the tests' copy (`satory deploy test`, `satory env vars test`), and
    `satory deploy staging` during a task, from another branch or with uncommitted changes goes to the copy, with
    a `↪` line in the progress. `--force` still deploys to staging.
  - **The copy's address is found, not assumed.** `.satory/run/test-env.json`/`.sh` hold the copy that runs,
    `.satory/run/satory` calls the installed CLI, and the e2e config takes the copy from
    `satory env vars test` when `SATORY_BASE_URL` is not set (QA, DevOps and the architect write it so) - one is
    brought up from the work tree when none runs, and a fixed fallback to staging is gone.
  - **The task's own e2e tests first.** When most of the suite is affected, the check after QA runs the task's
    own e2e tests before the whole suite; when they fail, the round goes back to Dev without waiting 35 minutes
    for the rest, and the whole suite stays due. `"e2e_task_first": false` runs the whole suite at once.
  - **A check that grows slower is reported.** The build, lint, unit and whole e2e commands are timed; when one
    takes 1.5 times as long as when it was first measured (and at least 3 minutes more), a `⚠` line says so,
    and again at each further step. `"check_trend": false` turns it off, `"check_trend_growth"` sets the factor.
  - **Unit tests run in parallel.** QA and the architect keep shared containers in one fixture for the whole
    test project, each class with its own database, and only tests that change the whole process in one
    serial collection (one project's .NET tests had grown from 13 to 26 minutes in one shared collection).

- **1.7.24** - three ways a build lost rounds or work without a word. A test of an earlier feature that fails in
  two rounds in a row is sent to Dev with "the task cannot finish while it fails, even when this task did not
  cause it - fix the cause in the app"; a third round blocks the task for the user (Dev and QA had passed a
  date-dependent layout failure back and forth for three rounds). A unit run whose tests all passed but which
  failed on an unhandled error (Vitest: a toast timer firing after the test environment was torn down) runs once
  more like a flaky test instead of costing a round. A queued plan change is dropped as "already planned" only
  when a task of the plan names its question - a question marked planned by hand dropped a whole milestone.

- **1.7.23** - a regression in an earlier feature comes back with QA's findings, not a round later: the check
  after QA also runs the e2e specs the task likely affects (the pages of the changed features, the files they
  name; in parallel copies when there are many), or the whole suite when most of it is affected. QA runs the
  new `satory qa-check <task>` before it returns - it changes nothing and lists what the check would restore
  (an earlier test changed without its line in "QA: adapted tests", a test renamed or gone) - so it puts that
  right instead of doing the round again (14 repeated QA runs in one project). A test flaky twice is planned
  automatically: the planner makes a task that stabilises it.

- **1.7.22** - the status line no longer shows a blocked task as running (`▶ T-018 r0` while it waited to be
  unblocked): a blocked or finished task keeps its state but is left out.
- **1.7.21** - the refresh of the status line is 5 minutes by default and set with `/satory-devteam:setup
  refresh=<minutes>`; `refresh=0` turns the timer off.
- **1.7.20** - the status line set up by `/satory-devteam:setup` refreshes every 5 minutes (`refreshInterval`: 300)
  also while the session is idle: a build in the background sends no messages for long stretches, and the line
  stayed on an old step.
- **1.7.19** - a round also resumes at the whole e2e suite: once QA, the UI review and Security passed, an
  interrupted build goes on with a fresh copy of staging and the whole suite, not with QA again. When the last
  whole suite failed, its failed tests run first, one after another; if they pass, the rest passed before on the
  same code and the suite counts as passed (failures from outside the task - a busy machine, a broken copy - no
  longer cost a round of Dev). A check that sends the round back, or work left uncommitted, ends the point.
- **1.7.18** - what the environments mount from the project (the bind mounts of the staging compose files) is
  shared by the user's staging and every copy, so an e2e run may not change it: the CLI compares those files before
  and after each e2e run, and a change fails the run with `[shared]` entries naming the files, for QA (a test works
  on its own temporary copy; the setup generates the shared files once, the same for all). In AGC a test
  regenerated the test PKI in place and the other copies rejected every signature. QA and the architect are told so.
- **1.7.17** - a note in the runner's prompt is found also when the transcript stores the prompt with every line
  after the first indented by two spaces: the indent of the BEGIN line comes off each line of the note, and the
  cksum decides. A multi-line note was not found and went the copied way.
- **1.7.16** - a note is no longer retyped by the runner: the workflow puts it into the runner's prompt between two
  `SATORY-NOTE <id>` lines, the command only names it (`SATORY_NOTE_PROMPT=<id>`), and the CLI reads it from that
  runner's transcript - the prompt exactly as written - checked against the cksum in the id. The runner had changed
  long notes in every way (quotes, apostrophes, symbols, cut words) and stopped builds many times; the copied way
  of 1.7.1-1.7.15 stays only as the fallback when the CLI cannot find the prompt.
- **1.7.15** - a line break in a note goes as the marker `@@NL@@`, which means nothing: the runner read ⏎ as a line
  break and typed one.
- **1.7.14** - the agents get an `export …` line for the tests' copy (its address, compose project and ports) and
  run it with every test or script: their own shell has none of these variables, so QA's test runs fell back to
  the user's staging and left three drafts there. The task, the reviews between tasks, QA, the UI and UX reviewers
  are told so.
- **1.7.13** - the host ports of the tests' copy go to the e2e runs only, not to every check: a unit test read
  `HOST_PORT` and the public URL of the copy as its own configuration and failed (6 tests of AGC).
- **1.7.12** - a spec file is not taken as naming the user's staging for a fallback inside an environment variable
  (`process.env.SATORY_BASE_URL ?? "http://localhost:8081"`): the CLI always sets those variables, so the string
  is never used. A new test of QA was kept from running for such a fallback.
- **1.7.11** - a note has nothing inside its single quotes for the runner to rewrite: an apostrophe becomes ’, a line
  break the visible ⏎ (sed turns it back before the CLI reads the note), a tab four spaces, other control characters
  go. The runner rewrote every quoting idiom it saw (`'\\''`, `'$'\\x27''`) and broke the command each time.
- **1.7.10** - an apostrophe in a note goes as `'$'\\x27''` like the control characters, not as the shell idiom
  `'\\''`: the runner "improved" that idiom into `'"'"'`, lost a quote on the way, and the command no longer parsed.
- **1.7.9** - the parallel copies no longer multiply the browsers: Playwright's own workers (half of the CPUs
  by default, or `pw_workers`) are divided between the shards, so together they stay what one run uses. A whole
  suite in one run is measured too (as 1) and measured once as the baseline: the copies are kept only when they
  beat it, and no more are tried once more were slower. Contention counts against one run's own retries. In AGC
  3 copies ran 21 browsers on 14 cores and were slower than one run.
- **1.7.8** - the parts of a long note end at a space or a line break, never inside a word: a part cut as "(_ot"
  came back from the runner as "(_other)…" four times - it completed what looked like truncated text.
- **1.7.7** - more failures in the parallel copies than the retry limit (an overloaded machine: tests time out)
  run once more one after another, and only those that fail again count; the others are recorded as contention
  (not flaky questions), so the next runs use fewer copies. Up to 400 failed tests are run again by name (was
  100). In AGC 3 copies of the whole staging failed 136 of 2,126 tests, nearly all on timeouts.
- **1.7.6** - a line of "QA: adapted tests" may have a remark in brackets before the colon ("- `path` (round 11):
  reason"): QA wrote one, the line was not recognised, and the adapted test file was restored.
- **1.7.5** - the checks and the tests get the host ports of the tests' copy in the variables the compose file
  takes them from (e.g. `HOST_PORT`), and what points at them; a deploy never gets them (they would move
  staging itself). A test of the published ports could not be made to pass in a copy without them.
- **1.7.4** - Dev's result no longer travels in the note of its checks (it made that note 10-14 KB, many parts
  to copy, and a long payload is what a safety check stopped): the CLI reads it from the workflow's journal for
  the point a resumed round goes on from.
- **1.7.3** - a note keeps every command on one line: a line break (and any control character) goes as `'$'\\xHH''`
  between single-quoted pieces. A note with real line breaks reached the runner indented, the runner removed the
  indent as markdown, and every part failed its cksum.
- **1.7.2** - a note longer than 1,200 characters is not copied in one go: it is written in parts, each with its own
  cksum and resent until it arrives exactly, into `.satory/run/notes/`, and the command reads that file after a cksum
  of the whole. A QA summary of several kilobytes came back changed from the runner three times in a row and stopped
  the build.
- **1.7.1** - notes go to the CLI in readable bash single quotes with their cksum, not as base64: a long base64
  payload piped to `base64 -d` looks like hidden code to a safety check, and the runner's command never ran (the
  build stopped on a step that "ended without an exit code"). In single quotes JSON keeps its backslashes as they
  are; the cksum check and the resend of 1.7.0 stay.
- **1.7.0** - a new model of the environments (the changes of 1.6.22 - 1.6.27, now one minor version):
  - **staging is the user's environment**: updated with main after every finished task, its data kept; no
    agent and no test uses it; `/satory-devteam:status` always starts with its URL;
  - **the tests run in their own copies of staging**, made from scratch for every round and every review
    between tasks (own compose project, database and ports read from the staging compose files) and
    removed with their data afterwards;
  - **the whole e2e suite runs in parallel copies by default** (at most half of the CPUs, the memory
    measured from staging), `"e2e_parallel": false` turns it off; spec files that name staging's own port or
    compose project do not run, and the `pinned` check fails until QA changes them;
  - **a unit test command runs only when its part of the code changed** since it last passed in the task;
  - **a resumed task goes on from where its round stopped** (the review or QA), not with a new round of Dev.
  The version number marks the change of model: a project built with 1.6.x keeps working (`"test_copies":
  false` keeps the tests on staging, as before).
- **1.6.27** - staging is the user's environment and the tests never use it: every round (and every review
  between tasks) brings up the tests' own copy of staging from scratch (`<name>-test`, its own database,
  ports read from the staging compose files) and removes it with its data afterwards; staging gets main
  after every finished task. The agents get the copy's URL and compose project. A spec file that names
  staging's own host port or compose project does not run, and the `pinned` check fails until QA changes it.
  The preview read from staging (1.6.24, 1.6.25) is gone: staging is that environment. `"test_copies":
  false` keeps the tests on staging.
- **1.6.26** - a note for the CLI (a check's findings, a journal entry) goes to the runner as base64 with its
  POSIX cksum instead of a bash ANSI-C string: the runner retypes the command, and a long note full of quotes and
  backslashes came back with one escape level less - invalid JSON that stopped a build. A copy that still differs
  fails the cksum, nothing runs, and the step is sent again (up to 3 times).
- **1.6.25** - the ports of a preview read from staging are chosen once (staging's + 1000, moved on by 10
  while one is taken) and kept from its first deploy; `satory status` gives `your_env` (the user's
  environment: its URL, its Mailpit, whether it runs yet) and `/satory-devteam:status` always starts with it,
  naming staging only as the tests' environment.
- **1.6.24** - the user's preview exists by default: without one in `deploy.environments` it is a copy of
  staging read from its compose files (`<name>-preview`, staging's ports + 1000), updated with main after
  every finished task with its data kept; `"preview": false` turns it off; `satory status` lists the URLs.
  Before a parallel e2e run the spec files that name staging's own host ports or compose project run
  against staging itself, beside the copies, which share the rest.
- **1.6.23** - the whole e2e suite runs in parallel copies of staging by default (`"e2e_parallel": false`
  turns it off): without `ports` and `env` they are read from the staging compose files (the host-port
  variables, the staging URL, the compose project, the env-file values that point at a port), each copy on
  free ports (base + 100 x its slot); at most half of the CPUs, and per copy the memory the running staging
  uses plus a browser; the Playwright setup runs once before the shards, and copies left by an interrupted
  run are removed first.
- **1.6.22** - a test command runs after QA only when its part of the code changed since it last passed in
  the task: a round that changes only the web app does not wait for the .NET tests (about 20 minutes on
  AGC). A command `cd X && …` looks at X/ and the shared files, one without `cd` at every file outside the
  `cd` folders of the project's commands; docs/ and .satory/ count for none. On by default;
  `"test_skip_unchanged": false` in `.satory/project.json` turns it off.
- **1.6.21** - a resumed task no longer starts over with Dev: a round interrupted after Dev's checks
  passed goes on with its review, and one interrupted after the review approved goes on with QA (the CLI
  keeps the point and Dev's result in the state; a rebase onto a newer main, a block or any later step
  ends it).
- **1.6.20** - the time of a CLI step the build waits on stays right when the steps of the UI review (beside
  QA) come between the turns of waiting on it.
- **1.6.19** - `env` of staging: more variables for the checks and the tests (e.g. the URL of a stub), so
  that ports can be laid out in order (preview, staging, the parallel copies) without relying on test defaults.
- **1.6.18** - a preview environment for the user and an ephemeral staging for the tests: `preview` is updated
  with main after every task, its data kept, with a backup before each update and the previous image and
  backup restored when the new one does not start; `staging` with `"ephemeral": true` gets a fresh database
  for every round and is removed after the task, a release and the build; `satory env ensure|down|status`;
  the agents are told never to use preview.
- **1.6.17** - the whole e2e suite in parallel (`e2e_parallel`): N shards at once, each against its own copy
  of staging (own compose project and database, ports from base + shard number), with N chosen
  automatically from the CPUs, the free memory and the measured runs (fastest seconds per test without
  signs of contention); `satory parallel` shows the choice; the status line sums the shards. In the project
  that asked for it, the whole suite of 2,744 tests ran 84 minutes one after another.
- **1.6.16** - a CLI step the build waits on (a check, the e2e suite) shows how long it has run since it
  started, not since the last turn of waiting on it, and `satory watch` reports it once; the task in the
  status line shows the round its agents work on (`▶ T-066 r4` while Dev's round 4 runs, not r3).
- **1.6.15** - you see what the build does now: the status line shows the agents that run and for how long
  (`▶ T-014 r3 · qa 12m + ui 10m`, `Planning: plan 81 answer(s) 4m`, `⚙ full e2e 41m` while a step runs),
  from the journals of the workflow; `satory status` lists them in `running`; the build skill follows the
  build with `satory watch`, which adds a line when an agent starts (▷) or a CLI step has run for 2 minutes
  (⚙) to the events of the progress log.
- **1.6.14** - the status line shows how far a running e2e check is (`🧪 e2e 5237/5757 (91%)`, from its log)
  and the coverage: the acceptance criteria with a test of all of them and the number of tests
  (`AC 93/201 tested (46%) · 9109 tests`); `/satory-devteam:status` gives the same numbers.
- **1.6.13** - the whole e2e suite can no longer be skipped silently: the CLI remembers that it is due after
  QA's check ran only the task's tests (`full_e2e_due`), the workflow calls `step full-e2e` every round and
  the CLI runs it or reports it was not needed, and `task finish` refuses a task whose whole suite is still
  due. Before, the workflow decided from the after-qa output relayed by the runner; one relayed without the
  scope let a task finish with only its own e2e tests, and the next task found 300+ failing tests.
- **1.6.12** - the two levels of e2e tests are the default: the widest Playwright project is found by listing
  the projects (without installing anything), and `"e2e_quick_projects": false` turns them off. 1.6.11 turned
  them on only with a setting.
- **1.6.11** - two levels of e2e tests (`e2e_quick_projects` or `commands.e2e_quick`): every task runs the
  whole suite in the given Playwright projects (its own tests at every width), and the end of a milestone
  runs it at every width once; what fails only there becomes one task. In the project that asked for it,
  the whole suite of a task took 85 minutes at three widths, about a third of a task's time.
- **1.6.10** - the UI reviewer reviews the app on staging while QA tests it, instead of after QA passed:
  when both find something, Dev gets both in the same round instead of in two rounds (10 of 31 UI reviews
  had sent a task back, often the round after QA did). Their CLI steps still run one after the other. QA
  asserts that the items a requirement names are present instead of pinning a whole list (unless the
  requirement is exhaustive): two of seven failures of the whole e2e suite were exact lists (the sections
  of a page, the secrets of a container) that a later task extended on purpose.
- **1.6.9** - a build cut off by a usage limit no longer hangs unnoticed: a stage agent (Dev, Reviewer, QA,
  UI, Security) that returns no result runs once more, told that the work tree may hold its partial work,
  before the task is blocked; the new `satory stall [--minutes 45]` reports whether the build shows any
  activity (progress events, runner steps, changed files, commits, check processes, agent transcripts), and
  the build skill checks it when the monitor expires quietly or a usage limit resets, then restarts a hung
  workflow.
- **1.6.8** - a flaky e2e test is one question whatever Playwright project it failed in
  (`[tablet-768]`, `[desktop-1280]`): before, each project opened its own question, so the occurrences never
  added up and the test was never escalated to `major`.
- **1.6.7** - the note of a CLI step goes on the command line (`--note-stdin <<< $'...'`, ANSI-C quoted)
  instead of in a here-document: the Workflow runtime now indents the task text its runner gets, the runner
  copied the indentation, and an indented `SATORY_EOF` no longer ended the here-document, so the step never
  started and the build stopped. The captured step is one line as well.
- **1.6.6** - every CLI step of the workflow writes its output to `.satory/run/sh/` (as the long steps
  did): when a runner returns something else than the output (a placeholder, a refusal), the workflow reads
  the real result from there, and runs the step again only when it never started. 1.6.5 handled only a
  refusal with a negative exit code; a placeholder with exit 0 still stopped the build. A flaky test whose
  name carried its duration ("(36s 277ms)") is recognised as the same test, so it escalates as it should.
- **1.6.5** - a runner that does not run its command (a negative exit code and no JSON, e.g. it took a
  message the user wrote to the main session as its own task and refused) gets the command once more
  instead of stopping the build; the runner is told that any other request it may see is not for it.
- **1.6.4** - `/satory-devteam:status` is a report first: it shows the progress and the remaining tasks and
  then asks what to do ("Only the overview", answer the questions, unblock the blocked tasks) instead of
  starting with the questions; `view`, `questions` or `blocked` as its argument skips that question. QA may
  list several adapted test files on one line of "QA: adapted tests" (`` `a`, `b`: reason ``): such a line was
  not recognised, the files were restored and QA had to redo the round's adaptations.
- **1.6.3** - an e2e check that fails runs its failed tests once more by default (Playwright: the same
  command with `--last-failed`; `"e2e_retry": false` turns it off): a single test that timed out under load
  cost a whole round of an hour. After the whole e2e suite fails, the next round runs only the tests that
  failed in QA's check (selected by file, exact title and project; minutes instead of 35) and the whole suite
  again after Security. Dev is told to
  dispute an earlier test that the task changes on purpose instead of working around it, and QA gets the
  failed tests to decide those disputes in the same round. The UI review is on by default (`"ui":
  {"review": false}` turns it off). A flaky unit test is recorded as "Flaky unit test", not "e2e".

- **1.6.2** - QA runs only the tests of its task: the unit tests it touches, its own e2e tests, the earlier
  e2e tests it adapted (by name) and at most a few earlier e2e files that test exactly what the task changes,
  never a prefix or a background batch. Once it has a blocking defect with a test, it finishes the round
  instead of searching earlier features for more. A task that changed the shell had QA run most of the e2e
  suite itself for over two hours, which the checks after it run anyway.
- **1.6.1** - the time limit of one command of a check is 90 minutes instead of 45 and can be set with
  `command_timeout_minutes` in `.satory/project.json`: a full e2e suite of 2,600 tests ran past 45 minutes
  and failed every round as a timeout, not as a failing test.
- **1.6.0** - the coverage register (`satory coverage`): every criterion with its tasks, its tests and a
  status, from the test names and the task files; QA names its tests by criterion; the digest, the milestone
  audit, the status and the release use it. The UX register (`satory ux`): the problems of the design audit
  and the UX reviews with id, page, severity and status; tasks plan them by id, the UI reviewer and later UX
  reviews verify them, the user may dismiss one.
- **1.5.0** - a register of findings per task (`satory finding`): stable ids, statuses, one-line list
  in the digest and a full record with history per finding; checks verify their open findings instead of
  reporting them again, Dev fixes or disputes each one, an unverified blocking finding stays open, the
  open non-blocking ones go to the polish task (before the merge), and the open ones survive an
  interruption and an unblock: the checks get them by id in the first round after it.
  The SPEC has a fixed format checked by `satory spec check`, and the digests are built from its model
  (`.satory/run/requirements.json`); NFRs as headings or bullets, criteria with their requirement's
  heading, open questions and bold words like SHA-256 never taken for requirements, ids in a wrong form
  reported as errors, the first definition of a duplicate id kept. Digest errors are logged in every step.
- **1.4.2** - fixes after a second review: the task's explicit requirements are never filtered out (a
  missing one is reported); the NFRs and the other cross-cutting SPEC sections are in every digest; an
  unblock clears the old findings with the round counter; the whole e2e suite in QA clears its earlier
  failure; dependencies still go to blocked tasks and the skipped ones are logged; previous non-blocking
  findings are shown apart ("already recorded for polish") so they are not reported again; a digest error
  is logged; build/lint failures keep their logs; "incomplete mini-spec" is defined; "AC-001.1 - 3 MB" is
  no longer read as a range.
- **1.4.1** - fixes after an independent review of 1.4.0: the minor findings of all rounds reach the
  polish task; the digest is rewritten by the CLI after Dev, QA and each review (no separate call) and
  never left stale; ranges, wildcards and noise in requirement ids, fenced blocks and nested bullets in the
  SPEC, bare mockup names; QA's and the whole e2e suite's findings are kept too, and a resumed task gets
  the failed ones as feedback; stale notes are removed on a fresh start; the edge-case rule keeps
  implementation correctness and the architecture as defects; the UI review covers pages fed by changed
  APIs and texts; the design step and the UX review wait until the task in progress is finished, and a
  plan change no longer adds dependencies to a started task (it is skipped instead of failing).
- **1.4.0** - cheaper rounds at the same quality (see "Cost of a round"): the context digest
  (`satory task context`), notes between rounds, reviews of what changed since the previous review (now
  also for the UI reviewer and Security, with the last findings kept across an interrupted build), QA and
  the Reviewer turn undefined edge cases into questions instead of failing the task, and every role batches
  its tool calls.
- **1.3.1** - a few failing unit tests (up to `unit_retry_max`, 3) run once more before the test gate
  fails; passing then counts, and they go to the register as flaky, as the e2e tests do.
- **1.3.0** - the design step: a UX audit, design directions as mockups, the chosen design for every page
  (`docs/design/`, `docs/UI.md`) and the tasks that build it, by the new `designer` agent and the UX
  reviewer as critic; it runs by itself once the UI foundation is built, and on request with the new
  `/satory-devteam:design`. Dev builds to the mockups and the UI reviewer checks against them.
- **1.2.2** - the register of questions is no longer passed through an agent's output (with ~190 items it
  came back cut, so the UX catch-up was skipped and the agents could not see the register): the CLI writes
  `.satory/run/register.md` and the agents read it; `plan json` gives the reviewed milestones.
- **1.2.1** - the UX review catches up by itself: finished milestones that were never UX-reviewed get
  one review of the whole app at the next boundary, without `uxReview=true`.
- **1.2.0** - nothing found is lost: the non-blocking findings of the Reviewer, the UI reviewer and
  Security become a polish task after every milestone; Security proposes hardening; the UX review runs
  twice (proposals, then a designer's critique) with the session's design skills, and `uxReview=true`
  runs it now.
- **1.1.0** - UX, not only conformance: Dev designs a page first, the UI reviewer judges presentation and
  usability and asks for a better design (and Dev updates `docs/UI.md`), the architect describes pages by
  purpose; after every milestone the new `ux-review` agent walks the whole app and its findings become an
  improvement task, done without asking.
- **1.0.2** - a gate run that failed on the environment (a package restore or network error such as
  "Restore operation failed", NU1301, ECONNRESET) also runs once more before it fails.
- **1.0.1** - `experimental.e2e_task_first` is no longer read; use `commands.e2e_task`.
- **1.0.0** - running only the task's e2e tests and the smoke tests in QA's check, with the whole e2e
  suite once after Security, is no longer experimental but always on (see "Tests in a round"). The
  command comes from `commands.e2e_task` and is derived for Playwright. The devops agent tags the smoke
  test `@smoke`.
- **0.10.8** - QA runs only the unit tests of the task and of the code it changes (filtered), not the
  whole unit suite: the check after QA runs the whole suite anyway, so a round no longer runs it up to
  three extra times (about 5 minutes each in a mid-size project).
- **0.10.7** - an adapted parameterised test may get new data (its cases are renamed with it) while the
  test keeps its cases; before, the renamed cases counted as deleted tests.
- **0.10.6** - `/satory-devteam:status` ends with a table of the remaining tasks (status, what each waits
  for, where it comes from) and what will still be added.
- **0.10.5** - with `roleFiles` the runner keeps its own definition (a default agent refused to record
  another agent's note it could not verify, and the build stopped).
- **0.10.4** - QA fixes how a flaky earlier test waits (listed as `flaky: <cause>` in "QA: adapted
  tests", what it asserts unchanged) instead of failing the task for it; the build skill passes
  `roleFiles` when the agents changed during the session, since Claude Code loads them once per session.
- **0.10.3** - Dev and QA stop every server or stub they start themselves (a `dotnet run` left running
  from the build output crashed later test runs).
- **0.10.2** - a build, lint or test gate whose run crashed (killed by a signal, a runtime or test host
  crash such as "Internal CLR error") runs once more before it fails, so a crash does not cost a round.
- **0.10.1** - the reviews check the database queries in detail, the naming (English identifiers, no
  other language in Latin letters, one name per concept), the robustness and magic values.
- **0.10.0** - reuse and efficiency: Dev reuses and extends existing code, the Reviewer searches the
  whole code base for duplicates and checks efficiency, QA reuses test helpers; after every milestone
  the new `code-health` agent reviews the whole code and its findings become one refactoring task.
- **0.9.5** - a newly flaky e2e test is reported in the progress too.
- **0.9.4** - the status line text is bright cyan.
- **0.9.3** - the status line text has an explicit colour, so it stays readable (`SATORY_STATUSLINE_COLOR`).
- **0.9.2** - "Later" postpones a question (status `deferred`): not counted as open, shown apart in the
  status, opened again when it comes back (a flaky test fails again, an agent raises it again).
- **0.9.1** - progress you can follow: every event goes to `.satory/run/progress.log`, the build skill
  reports each one in the conversation, and `satory statusline` is a status line for Claude Code
  (offered by the setup skill).
- **0.9.0** - fixes are bundled: the planner makes one task with subtasks for all the answers that go to
  the same place in the plan (separate tasks only for fixes that wait for later work), so the whole cycle
  runs once for all of them, not once for each; several planner tasks for the same place are merged
  automatically. A plan change can carry `subtasks` and `merge` (tasks still to do joined into the
  earliest of them, every reference moved to it); `/satory-devteam:request` uses both for fixes.
- **0.8.9** - no more duplicate questions from one round: the register list an agent gets now also
  holds the items Dev, the Reviewer and QA added earlier in the same round (before, all three saw the list
  from the start of the round and reported the same gap in their own words); `question add` returns the
  new items with their titles (`added_items`).
- **0.8.8** - more reaches GitHub: the task's branch after every step of a round (a copy of the work in
  progress, deleted when the task is merged; off with `"push_task_branch": false`) and `main` after every
  change between two tasks (queued requests and answers, the planner's tasks), not only at a task finish.
- **0.8.7** - a queued change with only `links` is applied too.
- **0.8.6** - the column **Source** in `docs/PLAN.md` (and `source` in `plan json`): the plan, a request, a
  milestone review, a task's Dev/Reviewer/QA or a flaky test, with the question ids; extensions of a task
  planned before after a `+`. A plan change takes `links` to name where existing tasks come from.
- **0.8.5** - the answered questions are planned again: `question list` grew past what an agent's tool
  output carries, so the planning between two tasks (and the register note and the milestone review)
  failed without a sign. `question list` is now small by default (open items in full, answered ones with
  the answer and refs, the rest by id, status and title); `--status a,b` filters, `--brief` shows only
  the identifying fields, `--full` everything. The planner reads the scenarios in `docs/QUESTIONS.md`.
- **0.8.4** - fewer duplicate questions and all in the documentation language: Dev, the Reviewer and QA
  get the items already in the register with each round and are told not to report them again, even
  reworded; the task context names the documentation language (`plan json` returns `language`), which
  every question uses. `/satory-devteam:status` asks the same question from several items once.
- **0.8.3** - a plan change can depend on the task that covers a question (`"depends_on": ["Q-028"]`,
  also in `depends`), e.g. on a task another queued change adds; `queue add` checks a change against the
  plan as it will be after the changes already waiting in the queue.
- **0.8.2** - queued changes build on each other: `queue begin` starts the new branch from the last queued
  one, and `queue apply` merges each with a merge commit (not a squash), so two queued edits of the same
  document (e.g. SPEC v4 and v5) merge in order without a conflict.
- **0.8.1** - `main` changes only between two tasks. New `satory queue begin|add|list|apply`: the
  documents of a change are written on their own branch and wait in `.satory/run/queue/` with the plan
  change; the build merges and applies them in order at the next task boundary (or at once on a clean
  main). `/satory-devteam:request`, `/satory-devteam:status` (SPEC changes from answers) and the
  architect's replanning during a build use it. `task finish` and `task block` refuse when main changed
  while the task ran, instead of reading main's plan (0.8.0); running the build again rebases the task.
  Replaces `plan add --queue` / `plan apply-queue` of 0.8.0.
- **0.8.0** - new `/satory-devteam:request` for input from the user at any time (defects, changes,
  ideas): analyst, then architect, then a plan change. `satory plan add` also adds milestones, extends
  tasks still to do (`updates`) and places tasks for a later milestone after that milestone; with
  `--queue` it waits in `.satory/run/plan-queue/` while a task runs and the build applies it at the next
  task boundary (`satory plan apply-queue`, before the planner). Fix: `task finish` and `task block` read
  the plan from main after switching to it, so a plan change made on main while a task ran is no longer
  overwritten. New register kind `request`.
- **0.7.3** - the default limit for retrying failed e2e tests (`e2e_retry_max_percent`) is 3 % of the
  run instead of 1 %.
- **0.7.2** - flaky e2e tests no longer cost a round: with `commands.e2e_retry` the failed tests of an
  e2e check run once more when at most `e2e_retry_max_percent` (default 1 %) of the run failed; passing
  on the retry passes the check and records the test as flaky in the register (`minor`, `major` after 3
  times). The journal and the build log name the flaky tests.
- **0.7.1** - QA runs the unit tests and the e2e tests it added or changed, no longer the whole e2e
  suite: the orchestrator runs that right after QA (and again before the task finishes with
  `e2e_task_first`), so the whole suite no longer ran twice per round (about 20 minutes saved per
  round at ~950 e2e tests).
- **0.7.0** - a new approach to the user's decisions: they no longer stop the work. Gaps in the data
  rules are collected as questions (analyst before the SPEC, Dev, Reviewer and QA in every task, the
  `auditor` after every milestone), the user answers them with `/satory-devteam:status` whenever it suits
  them, the answers go into the SPEC and the `planner` turns them into tasks between two tasks of the
  build. Only open critical questions hold the start of a new milestone. Includes 0.6.0-0.6.2; no other
  changes since 0.6.2.
- **0.6.2** - answered questions become tasks automatically: between two tasks (and when the build
  starts on main) the new read-only `planner` agent plans them, and the new `satory plan add` inserts
  the tasks ahead of the work that builds on them, adds dependencies to tasks still to do and marks the
  questions `planned` or `resolved` (new status for answers that keep the current behaviour).
  `plan json` returns the milestones.
- **0.6.1** - open critical questions keep the next milestone from starting (the started milestones are
  finished); the build summary reports `waiting_for_answers`. Off with `"critical_questions_gate": false`.
- **0.6.0** - questions for the user that never stop the work (see "Questions for the user"): the
  analyst's data rules pass before the SPEC is approved; Dev's `assumptions` and the Reviewer's and QA's
  `spec_gaps` in every task; the new `auditor` agent reviews each finished milestone (also milestones
  finished before the upgrade, at the next build). New `satory question add|list|answer|plan|reviewed|flush`,
  the register in `.satory/questions.json` and `docs/QUESTIONS.md`, `/satory-devteam:status` walks through
  the open items, the build summary counts them and the release warns about critical ones.
- **0.5.2** - `step after-qa` splits the e2e tests only when the workflow says it runs `full-e2e`
  (`--split-e2e`): a workflow started with an older script keeps running the whole suite in QA's check
  instead of finishing a task without it.
- **0.5.1** - `e2e_task_first` runs the whole e2e suite once, in the new step `full-e2e` after
  Security and before Docs, instead of in every round whose task tests pass. A failure there sends the
  task back to Dev, and the next round runs the whole suite in QA's check again.
- **0.5.0** - experimental `e2e_task_first` setting (see "Experimental settings"): QA's check runs
  the current task's e2e tests first and the whole suite only when they pass. Off unless set in
  `.satory/project.json`; the journal and Dev's feedback say when only the task's tests ran. The QA
  agent puts the task id in every e2e test title.
- **0.4.5** - a long step no longer stops the workflow when its runner returns too early. A step
  that runs longer than the 10-minute Bash limit (e.g. `step after-qa` with the whole e2e suite) moves to
  the background, and the haiku runner sometimes returned right away with no output instead of waiting:
  the workflow stopped with "unparsable output" although the step finished fine. Now:
  - the long steps (`after-dev`, `pre-qa`, `after-qa`, `security-scan`, `task finish`) run on a sonnet
    runner (`runnerLong` in the workflow's models), the quick ones stay on haiku;
  - their stdout and exit code are also written to `.satory/run/sh/`; when the runner's answer has no
    result, the new `satory wait <id>` collects it there, in calls of up to 9 minutes (3 hours in total),
    and reports a step that never started or died. A step is still never run twice;
  - `satory workflow` empties `.satory/run/sh/` before each run.
- **0.4.4** - The runner returns its result only after the Bash result has arrived. Before, a runner
  could answer in the same message as the Bash call with a placeholder, so the workflow stopped with
  "unparsable output" although the command had run.
- **0.4.3** - QA can adapt a test from an earlier task when the current task's requirements
  contradict it (e.g. a placeholder page that became a real one). Before, the add-only guard restored
  every changed line of an earlier test file, so such a task could never pass. QA lists each adapted file
  with the reason in the new "QA: adapted tests" section of the task file; unlisted changes are still
  restored, an adapted file may not lose lines, test names must stay, and every adaptation is recorded in
  the journal. Dev disputes such tests instead of blocking with a question.
- **0.4.2** - the runner that executes the `satory` steps calls Bash with the maximum timeout
  (600 s) instead of the 120 s default: on a slow file system (e.g. WSL `/mnt/c`) `step after-dev`
  (build + lint) ran past 120 s, moved to the background and the workflow stopped with
  "unparsable output". The default limit of rounds per task is now 33 (was 7).
- **0.4.1** - the CLI works on Python 3.10-3.12 again: the file guards used `PurePath.full_match`
  (Python 3.13+) and crashed in `step after-dev` on Ubuntu 24.04 (Python 3.12). The glob matching is now
  built in and behaves the same on every version; `doctor`, `setup` and the CLI itself report a python3
  older than 3.10.
- **0.4.0** - English and UI quality:
  - everything (agents, skills, templates, CLI messages, workflow) is in English; each project's
    documentation language is still set by `language` in `.satory/project.json`;
  - UI foundation: the analyst asks about look and feel, the architect picks a component library and
    writes `docs/UI.md`, task T-002 builds the shared shell and components;
  - new `ui-reviewer` agent between QA and Security: screenshots at three viewports, axe scan, checks
    against `docs/UI.md`;
  - QA adds permanent axe and no-horizontal-scroll tests for new pages;
  - the architect asks for the preferred stack instead of assuming .NET;
  - moved into the `satory-claude-helper` marketplace.
- **0.3.0** - renamed from `satory` to `satory-devteam`.
- **0.2.1** - the CLI runs through `python3`, LF line endings enforced.
- **0.2.0** - first release: analyst, architect, autonomous build workflow, status, release.
