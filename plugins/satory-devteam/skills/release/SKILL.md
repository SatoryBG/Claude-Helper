---
name: release
description: Satory release - promotes the current state from staging to production (local Docker) only after explicit approval by the user.
argument-hint: "[version, e.g. 1.2.0]"
disable-model-invocation: true
---

# Satory: release to production

CLI: `SATORY="python3 ${CLAUDE_PLUGIN_ROOT}/bin/satory"`. You work in the project directory.

First `$SATORY plan json --brief`: when `milestone_branches` is true (the project's CI publishes production
from main), follow **Milestone branches** below and skip sections 1-5. Otherwise go on with section 1.

## Milestone branches
Every milestone has its own branch (`milestone/<id>`); the users test a finished milestone in the acceptance
environment, and a release merges that branch into main, whose CI publishes it. Nothing is deployed here and
a running build does not have to stop: the release works in temporary worktrees.

1. `$SATORY acceptance`: the open milestones (`milestones`, the oldest first, with `complete`), the released ones
   and the acceptance environment (`acceptance`: url, milestone, commit). Only the oldest open milestone can go,
   and only when it is complete. If the acceptance environment does not run its branch's head, say so: run
   `$SATORY acceptance sync` and let the users look again first (or the user accepts it untested, below).
2. Show what goes in: `git log <latest tag>..milestone/<id> --oneline` (or since the main branch), the
   `## [Unreleased]` section of `CHANGELOG.md` on that branch (`git show milestone/<id>:CHANGELOG.md`), the
   acceptance URL, the coverage (`$SATORY coverage`) and the open questions as in section 2 below (critical
   ones of this milestone: recommend answering them first).
3. Version as in section 3 below (the first release of a new product line may be `1.0.0`; ask when unsure).
4. Approval (mandatory) with AskUserQuestion, asked every time, even when the user chose before:
   - "Release vX.Y.Z - merge directly into main" (first: the default) - merged here with `--no-ff`, tagged
     and pushed; CI publishes it;
   - "Release vX.Y.Z - through a pull request" - a pull request to main that waits for the CI checks (up to
     3 hours) and is merged only when they pass;
   - "Not now".
   Release nothing without an explicit yes; it applies to this version only. If the acceptance environment runs
   another commit, add that to the question and pass `--untested` only when the user says so.
5. `$SATORY release --version X.Y.Z --merge direct|pr` (`--milestone <id>` is the oldest open one by default).
   It merges main into the milestone branch first (a fix pushed to main), moves Unreleased into the version in
   the changelog, merges into main, tags `vX.Y.Z` and pushes; the later milestone branches get the release at
   the next boundary between two tasks. Show the result: `pushed`, the pull request (`pr`), and that CI
   publishes it (the GitHub Actions run of main). A pull request whose checks failed is left open
   (`stage: "checks"`): show the failed checks; nothing reached main.
6. After it, the acceptance environment shows the next milestone once that one is finished.

A fix for production after a release is a task in the next open milestone (`/satory-devteam:request`), or a
commit pushed to main by hand: the build merges main into the milestone branches at the next boundary.

## 1. Preliminary checks
- `$SATORY status`: you are on `main`, no tasks are in progress, staging is `healthy`.
- `git status` is clean.
- Latest version: `git describe --tags --abbrev=0` (there may be none).

## 2. What goes in
Show the user:
- the `## [Unreleased]` section of `CHANGELOG.md`;
- `git log <latest tag>..HEAD --oneline` (or the whole log if there is no tag);
- the staging URL, so they can look at it themselves before deciding;
- the blocked tasks, if any (they do **not** go in);
- the coverage of the acceptance criteria: `$SATORY coverage --refresh` (lists the tests first). Show its
  counts and every criterion that is `untested` (a done task covers it, no test) or only `claimed` (named
  in a task file, no test carries the id), with its title. They are not tested automatically in what goes
  to production; recommend planning the tests first (`/satory-devteam:request`) and continue only if the
  user says so in the approval below;
- the open questions for the user (`$SATORY question list --open`). If any is `critical`, list them and
  say that they can make the numbers or data wrong in production; recommend answering them first
  (`/satory-devteam:status`) and continue only if the user says so in the approval below.

## 3. Version
If there are `$ARGUMENTS`, use them. Otherwise propose one by SemVer: new functionality bumps minor, fixes
only bump patch, and the first release is `0.1.0` (or `1.0.0` if the user considers the product complete).

## 4. Approval (mandatory)
Ask with AskUserQuestion: "Release vX.Y.Z to production" / "Not now". **Release nothing without an explicit yes.**
The approval applies to this version only.

## 5. Release
`$SATORY release --version X.Y.Z`. The command:
- moves Unreleased into the version in the CHANGELOG;
- makes a commit and the tag `vX.Y.Z`;
- deploys to prod **the same image** that passed staging (if code changed after it, it first builds and
  goes through staging);
- runs a health check and pushes with the tags, if there is a remote.

Show the prod URL and the health check result.

## If something goes wrong
The previous prod image is in `$SATORY status` → `deploy.prod.previous`. Rolling back:
`$SATORY deploy prod --image <previous image>`, but only after the user confirms.

## Stopping an environment
`docker compose -p <name>-staging down` or `docker compose -p <name>-prod down`, where `<name>` is
`name` from `.satory/project.json`. The compose file is not needed, because the containers are found by
the project name.
