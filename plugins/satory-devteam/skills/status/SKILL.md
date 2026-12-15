---
name: status
description: Satory status - shows how far the project has got, the blocked tasks and the questions for the user; records the answers and unblocks the tasks.
argument-hint: "[view|questions|blocked] [path to the project]"
disable-model-invocation: true
---

# Satory: status and unblocking

CLI: `SATORY="python3 ${CLAUDE_PLUGIN_ROOT}/bin/satory"`. The project is the path in `$ARGUMENTS` or the current
directory; the words `view`, `questions` and `blocked` in `$ARGUMENTS` choose what happens after the report
(step 2).
Talk to the user in the language they write in.

1. `$SATORY status` and `$SATORY plan json`. Always start with the user's environment, `your_env` in the
   status: "Your environment: <url>" (and its Mailpit, when given), updated with main after every finished
   task; no agent and no test uses it (they work in temporary copies, made from scratch and removed after
   use); if `deployed` is false, say that it is created when the next task finishes. Then show briefly:
   - how many tasks are done, in progress, blocked and to do, and which one is next;
   - how many stages have run (`stages` in the status): the total and per stage - Dev (and DevOps), the review,
     QA, UI, Security, e2e, Docs - each with how many passed and how many were sent back or failed, in one short
     line under the tasks (e.g. "Изпълнени етапи: 1244 - Dev 313, ревю 307 (66 върнати), QA 250 (108 паднали), ...");
     `partial` means the count before `since` was taken from what progress.log still held;
   - what runs now: `running` in the status (the agents of the build and how many minutes each has run;
     `runner` marks a CLI step such as a check) and `e2e_progress` when an e2e check runs;
   - what happened last: `tail -n 10 .satory/run/progress.log` (one line per event of the build);
   - with milestone branches (`branches` in the status is set): the work branch, the open milestones (finished ones
     wait for the users' acceptance test), the acceptance environment (URL, milestone, commit) and the released
     milestones with their versions; a finished milestone is released with `/satory-devteam:release`;
   - staging (yours), a preview if set, prod: URL (`urls`), image, when; the tests' copy only when one
     runs now (`test_env` in the status); the remote;
   - where the history is: `docs/JOURNAL.md` (for humans; the agents do not read it);
   - the open questions for the user (`questions` in the status): how many, how many critical. Flaky tests
     that passed cleanly since they last failed (`watching`) are not among them and are not asked about: they
     may be fixed or were a passing glitch; one that fails again is open again, and one that passes 5 runs in
     a row disappears from the register (`flaky_clear_after` in `.satory/project.json`, 0 turns it off).
   - the coverage of the acceptance criteria: `$SATORY coverage` (from the latest test list): the counts,
     the share of all criteria that have a test (`tested` of the sum, in %), the number of tests listed
     (`tests_listed`), and the `untested` and `claimed` criteria by id and title (details in `.satory/run/coverage.md`).
   - the UX register: `$SATORY ux list` - the counts (open, planned, resolved, dismissed); the open ones by
     id, page and title when the user asks. A problem the user does not want solved:
     `$SATORY ux dismiss <id> --note-stdin` with their reason.
   - queued changes waiting for the next task boundary: `$SATORY queue list` (how many). If the build
     reported that one could not be merged (a conflict with what a task changed), rebase its branch onto
     main and resolve it with the user (`git rebase main <branch>` in a worktree of that branch); the
     build retries it at the next boundary.
2. **The user decides what comes next.** The status is a report first: show step 1 and the table of the
   remaining tasks (step 6), and change or record nothing unless the user chooses it. Then, only when there
   are blocked tasks or open questions, ask once with AskUserQuestion what to do now - a single choice
   (`multiSelect: false`), so one click answers it, with only the options that apply:
   - "Only the overview" - first and recommended; nothing else happens;
   - "Answer the questions" - with how many are open and how many critical (step 5);
   - "Unblock the blocked tasks" - with their ids (steps 3 and 4);
   - "Both" - the questions, then the blocked tasks (only when there are both).
   The argument skips the question: `view` shows only the report, `questions` goes straight to the
   questions, `blocked` straight to the blocked tasks.
   **While the user answers** (any choice but "Only the overview"), the build must not plan half of the
   answers: run `$SATORY question session begin` before the first question and `$SATORY question session end`
   right after the last answer or unblock is recorded - also when the user stops early. In between, a running
   build waits at the next boundary between two tasks (before it plans the answers and starts the next task);
   every `question answer` keeps the session alive, and one idle for 20 minutes is over by itself. Open critical questions keep the next milestone from
   starting - say so in the report, but the user still decides when to answer them.
3. **Blocked tasks** (when the user chose them): for each, show the reason (`reason`) and classify it:
   - **Question from an agent** (business decision): ask the user (AskUserQuestion with options or a
     free answer). If the answer changes the requirements, update `docs/SPEC.md` (version + a history
     row) and commit on main. If it changes the UI direction, update `docs/UI.md` the same way.
   - **Rounds used up**: show the last feedback. Offer options: (a) guidance from the user, with which
     the task starts again; (b) replanning with `/satory-devteam:architect`, e.g. splitting the task;
     (c) it stays blocked. If the last stage was `ui`, also offer (d) adjusting `docs/UI.md` when the
     findings show that the guide itself is unclear or too strict.
   - **Technical error**: show the log and propose a fix.
   - **No longer needed** (another task or a later run covers it, the need went away): offer to drop it. Only
     with the user's yes: `$SATORY task drop T-00X --note-stdin` with the reason, on a clean main (between two
     tasks). It stays in the plan for the record ("dropped" in `docs/PLAN.md`), the build no longer sees it and
     no count includes it. A task that others depend on is refused: change their dependencies first; the
     `planned_questions` it returns are answered again or dismissed with the user.
4. Unblocking, with the answer or the guidance as text:
   ```bash
   $SATORY task unblock T-00X --note-stdin <<'SATORY_EOF'
   <the user's answer>
   SATORY_EOF
   ```
   The answer is recorded in the task as a "Clarification from the user", the round counter is reset,
   and the work on the branch continues from where it stopped.
5. **Questions for the user** (when the user chose them; they never stop the work, the user answers when
   it suits them).
   `$SATORY question list --open` returns them: `question` (the SPEC does not define it), `decision` (Dev
   chose, confirm it), `fix` (defined but not enforced), `test` (not covered by a test), `verify` (a check of
   an external system that needs the user: a card, a PIN, their account - Dev could not test it
   automatically), from Dev, the Reviewer, QA and the milestone reviews. The user may also pick only the critical ones.
   - Items that ask the same thing (another wording or language, from different agents) are asked once:
     say which ids they are and record the same answer for each.
   - Go from critical to minor. For each, show the title, the concrete scenario from `detail` and the
     refs in a few lines, then ask with AskUserQuestion: the `options` (the first is recommended), plus
     "Later" (postponed) and "Not needed" (dismissed). For `fix`/`test`: "Plan it" / "Later" /
     "Not needed". For `verify`: show the steps from `detail` as a short numbered list, then "It works" /
     "It fails" (record what the user saw: the error text or the screen) / "Later"; it is not a question
     of reading the documentation, so never ask the user which variant is right. Up to 4 questions per AskUserQuestion call.
   - Record each answer (the option or the user's own text, with a short reason if they gave one):
     ```bash
     $SATORY question answer Q-00X --note-stdin <<'SATORY_EOF'
     <the answer>
     SATORY_EOF
     ```
     For "Not needed" add `--status dismissed`; for "Later" add `--status deferred` with no note (it is
     not counted as open; a flaky test that fails again or an agent raising the same item opens it
     again). A critical item cannot be postponed: for "Later" record nothing, it stays open.
   - The status shows the postponed ones (`questions.deferred`) apart from the open ones; go through
     them again only when the user asks (`$SATORY question list --status deferred`).
   - Answers that change the requirements go into `docs/SPEC.md` (version + history row, the affected
     R-IDs; a decision becomes an acceptance criterion with concrete values). `main` changes only between
     two tasks, so write the SPEC through the queue: `$SATORY queue begin` (a worktree of main on a new
     branch), edit `docs/SPEC.md` under its `dir` in its fixed format (requirement headings, criteria and
     NFR bullets with their ids), check it with `$SATORY --project <dir> spec check` (fix every error), then
     `$SATORY queue add --branch <branch> --dir <dir> --source answers --message "docs: specification vN"`
     with `{}` on stdin. It is merged at once on a clean main, or by the build after the current task.
   - Answers that need code changes (a different behaviour than built, an accepted `fix` or `test`) are
     turned into tasks automatically: the build runs the `planner` agent between two tasks (and when it
     starts), puts the new tasks ahead of the work that builds on them and marks the questions
     `planned` or `resolved`. Nothing to do for the user; if no build is running, suggest
     `/satory-devteam:build`.
   The register is in `.satory/questions.json` and readable in `docs/QUESTIONS.md` (both updated on main
   at the next task finish, or now with `$SATORY question flush` when on main).
   Open `critical` items keep the next milestone from starting (the started ones are finished): say so
   when there are any.
6. **The remaining tasks** - always last in the report, as one table (headers in the user's language),
   from `$SATORY plan json`: every task that is not done - first the one in progress and those to do, in plan order, then the
   blocked ones (they do not run in the coming rounds), in plan order:

   | # | Task | Milestone | What it covers | Status | Waits for | Source |
   |---|---|---|---|---|---|---|
   | 1 | **T-052** | M4 | the title | in progress | - | the `source` field |
   | 2 | **T-053** | M4 | … | to do | T-052 | Q-135 |

   - `#` counts from 1; the task id in bold; "Milestone" is the task's `milestone` (the user sees from it how the
     remaining work is spread over the milestones); "What it covers" is the title;
   - one row per task, never a range or a group of tasks in one row;
   - above the table, one line with the remaining tasks per milestone (e.g. "D1: 18, D2: 13, D3: 14");
   - "Status": in progress, to do or blocked (blocked with its reason in a few words);
   - "Waits for": the `depends_on` tasks that are not done yet, or `-`;
   - "Source": the `source` field (the plan, a request, the review of a milestone, the questions).
   Under the table, in two short paragraphs: what will still be added (queued changes, answered
   questions the planner has not turned into tasks yet, and where they will likely go) and what comes
   after the last milestone (its code health review, then `/satory-devteam:release`).
7. If there are tasks to run, suggest `/satory-devteam:build`. For a defect the user found or a new idea,
   point to `/satory-devteam:request` (it works while a build is running).
