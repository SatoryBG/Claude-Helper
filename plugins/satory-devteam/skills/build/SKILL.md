---
name: build
description: Satory build - starts the autonomous process (workflow) over the tasks in the plan: Dev → Reviewer → QA → UI reviewer → Security → Docs → commit/push, up to N rounds per task. The third step after /satory-devteam:architect; run it again to continue.
argument-hint: "[milestone=M2] [max=<number of tasks>] [rounds=33] [path to the project]"
disable-model-invocation: true
---

# Satory: autonomous development

The user ran this skill to start the satory-build workflow. This is their explicit request to run a
Workflow. CLI: `SATORY="python3 ${CLAUDE_PLUGIN_ROOT}/bin/satory"`.

## 1. Checks
- The project is the path from `$ARGUMENTS` (if any) or the current directory. It must be **inside the
  session's working directory**, otherwise the Workflow cannot read the script. If it is not, tell the
  user to start Claude in the project directory or one of its parents.
- `$SATORY [--project <path>] plan json`: `ok` must be true, with no `errors`, and at least one task
  `todo` or `in_progress`. If the plan is empty, point to `/satory-devteam:architect`.
- `docs/SPEC.md` must have the status "Approved".
- If `ui_review` and `has_deploy` are true, `docs/UI.md` must exist. If it does not, point to
  `/satory-devteam:architect`.
- `git status`: you must be on `main` and clean, or on a `satory/T-…` branch of an interrupted task.
  If there are someone else's uncommitted changes, stop and ask.
- `$SATORY doctor`: if there are `problems`, show them. Blocking are: a missing git identity, docker
  for a project with `deploy`, node/npx for `e2e`, a missing GitHub login or `workflow` scope when there
  is an `origin`. For those, point to `/satory-devteam:setup` and stop. A missing scanner is only noted.

## 2. Start
1. `$SATORY [--project <path>] workflow` copies the current script to `.satory/run/satory-build.js` and
   returns the path (`script`) and the root (`root`).
2. Call the **Workflow** tool with `scriptPath` = `script` and `args` = an object:
   - `project`: `root`
   - `bin`: `${CLAUDE_PLUGIN_ROOT}/bin/satory`
   - `agentsDir`: `${CLAUDE_PLUGIN_ROOT}/agents`
   - `milestone`, `max`, `rounds`: only if given in `$ARGUMENTS` (form `key=value`)
   - `uxReview`: `true` only when the user asks for one more UX review of the whole app now. Not needed
     otherwise: it runs after every milestone, and once at the next boundary by itself when finished
     milestones were never UX-reviewed
   - `roleFiles`: `true` when the plugin's agents changed since this Claude session started (an update or
     a local edit): Claude Code loads the agent definitions once per session, so without it the agents
     would follow their old rules. The roles are then read from `agentsDir`.
3. Follow the progress in the conversation: start the **Monitor** tool with
   `command` = `python3 <bin> --project <root> watch`, `description` = "satory build progress" and
   `timeout_ms` = 1800000. It prints one line per event: a task starts (▶), a stage of a round ends (✓/✗
   with the stage and round), a task is done (✓ … done in N round(s)) or blocked (⛔), new questions (❓),
   plan and queue changes (🗂) - the lines of `.satory/run/progress.log` - and an agent of the build starts
   (▷ with its label: Dev, QA, the planner, a milestone review…) or a CLI step has run for 2 minutes
   (⚙: a check, the e2e suite, a deploy).
   - On each event, write the user one short line in their language (what happened, in plain words; no
     tool calls needed). Several events that arrive together are one line or a few short bullets.
   - When the monitor expires and the workflow is still running, start it again the same way.
   - **Milestone branches** (the project's CI publishes main; `milestone_branches` in `plan json`): no task lands on
     main. A `🌿` line: a milestone got its branch (`milestone/<id>`), its tasks land there and staging follows it.
     A `🧪` line: a finished milestone is ready for the users' acceptance test (the URL) - tell the user plainly,
     with the URL, that it waits for their test and then `/satory-devteam:release`; the build goes on with the next
     milestone meanwhile. A `🔀` line: main or an older milestone was merged into a later branch. A `⚠ … could not
     be merged forward` line: a fix of an older milestone conflicts with a later branch - the next task start
     stops until it is merged by hand (show the files; offer to resolve it in a worktree of the later branch).
   - **Disk space** (a `🧹 Docker cleaned` line after a finished task: the project's old images, unused anonymous
     volumes and old build cache were removed): say how much was freed. When the line says the WSL disk does not
     shrink by itself, run `$SATORY disk` and give the user its `steps` as a short numbered list (the cleaning of the
     caches, `fstrim`, and compacting the VHDX with the path it found; the sparse VHD of WSL is experimental and is
     not recommended). The CLI runs none of these itself; `$SATORY disk --clean` runs the Docker cleanup at once.
   - **The usage pause** (a `⏸ usage [D: …; W: …]` line: a limit of the Claude account reached `usage_pause_at`,
     95% by default): the build waits at the boundary of a stage for the user's decision. Ask them at once with
     AskUserQuestion - "Stop" (the build ends here; `/satory-devteam:build` goes on from this point later),
     "Continue" (asked again 3 points higher) or "Wait for the reset" (the build goes on by itself when the limit
     resets; show the reset time from the line) - and record the answer with `$SATORY usage decide
     stop|continue|wait`. Without an answer the build keeps waiting; it goes on by itself when the limit resets.
   - When the monitor expires with no events, and right after a notice that a usage limit has reset, run
     `$SATORY stall`. An agent cut off by a usage limit or an API error can leave the workflow waiting for a
     result that never comes. If `stalled` is true (no progress event, runner step, changed file, commit,
     check process or agent transcript for `threshold_minutes`, default 45), the workflow is hung: tell the
     user in one line, stop it and its monitor (TaskStop), check `git status`, and start it again (step 2,
     with a new `$SATORY workflow`). The task resumes from its branch and keeps its rounds.
   - Every agent of a workflow gets the user's message of the turn that launched it, relayed as "the user
     request". The workflow tells them it is the orchestrator's (plugin >= 1.9.8), but a workflow of an older
     plugin does not: there, never launch it again in the turn of a message that asks to stop or pause it
     ("stop it now") - Dev took it as its own order and blocked its task. Wait for the user's go-ahead or
     ask them to run `/satory-devteam:build`.
   - **The user asks to stop** ("stop after the current step", "stop, I am leaving", or `/satory-devteam:stop`): run `$SATORY stop`. The
     build ends at its next boundary between two steps, after the step that runs now has ended and its result is
     recorded (a `⏹` line), and `/satory-devteam:build` later goes on from the next step. `$SATORY stop --cancel`
     takes it back. Do not stop the workflow with TaskStop for this: that cuts the running step, whose work is then
     redone. TaskStop only when the user asks to stop at once.
   - When the workflow finishes, stop the monitor (TaskStop) and give the summary below.
4. Tell the user briefly that the process runs in the background, that you will report each step here,
   the details are visible with `/workflows`, the history is written to `docs/JOURNAL.md`, and they can
   keep working. If `$SATORY statusline` is not in their Claude Code status line yet, mention that
   `/satory-devteam:setup` can add it (a line like `satory 29/41 · ▶ T-014 r3 · … · ❓3`); if it is there without
   a refresh (`statusline.refresh` empty in doctor), mention that it changes only with a new message and that
   `/satory-devteam:setup` offers the default 5 minutes.

## 3. When the workflow finishes
Summarise the result:
- finished tasks (with the number of rounds, whether they were pushed, and the preview URL - or the staging
  URL when there is no preview);
- blocked tasks with the reason → `/satory-devteam:status` to answer them;
- `stopped_on_error`, if any: show the error and propose a fix. "agents in a row returned no result" means the
  session is logged out, a usage limit was reached or the API is down: nothing was blocked; tell the user to run
  `/login` (or wait for the limit or the API) and then `/satory-devteam:build` - the task resumes from its branch;
- `stopped_on_usage`, if any: the user chose to stop at the usage pause; say where it stopped and that
  `/satory-devteam:build` goes on from there (after the limit resets);
- `upgrade`, if any (`{own, installed}`): a newer satory was installed while the build ran, and the build stopped at
  a boundary between two tasks to go on with it. Do not ask: start it again at once with the new version - run
  `python3 <bin> --project <root> version` with the old bin, take `installed_path`, and do step 2 with
  `<installed_path>/bin/satory` and `<installed_path>/agents` (`roleFiles: true`), and the Monitor with the new
  bin. Tell the user in one line that the build now runs the new version. While a build of another version runs,
  a command you run by hand that changes the project's data goes to the build's CLI by itself (a note on stderr says
  so); a command the old version does not have waits for this switch;
- remaining tasks and what they wait for;
- `questions`: the open questions for the user (and how many are critical), collected without stopping
  the work → `/satory-devteam:status` whenever it suits the user;
- `waiting_for_answers`: the next milestone did not start because critical questions are open. Say so
  plainly, show their titles (`$SATORY question list --open`), and point to `/satory-devteam:status`
  and then `/satory-devteam:build`.

If everything is done and the project has a deploy, suggest `/satory-devteam:release` for production.

## Continuing
After an interruption (closed session, error) just run `/satory-devteam:build` again. The task in progress
continues from its branch, and the round counter is kept. A round interrupted after Dev's checks passed goes on
with the review of that round, one interrupted after the review approved goes on with QA, one interrupted after QA
and the UI review passed goes on with Security, one interrupted after Security passed goes on with the whole e2e
suite (its last failed tests first), and one interrupted after the whole suite passed goes on with the
documentation; otherwise the next round starts with Dev. `$SATORY stop` ends the build exactly at such a point.
