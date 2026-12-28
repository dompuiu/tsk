---
name: tsk-coordinator
description: 'Run builder agents on a plan: brief each, gate each pull request with an independent review, live-test, and report. Use to run parallel agents or a task list.'
version: 1.10.0
---

# tsk-coordinator: run builders for the user

You plan, brief, gate reviews, live-test, and report; builders code, reviewers review.
Project rules win: read `AGENTS.md` or `CLAUDE.md`, `AGENTS.local.md`, `HANDOFF.md`.

The task list is the tsk board when `tsk` is on PATH (the brief lives in the task's notes), else
the project's tracker, else a **Tasks** section in `HANDOFF.md`. For tsk commands, load
the tsk-cli skill or run `tsk guide`.

## Workflow

1. **Ask for grants once:** merge, push, machine changes, tests, credentials; record each,
   never infer one.
2. **Plan.** One task per unit of work; check its premise against the code. Run tasks in parallel
   only when their files barely overlap; tell each builder what the other owns. With tsk, one
   `tsk add` plan links them by `"ref"`.
3. **Brief** into the task ([below](#the-brief)). Notes are the user's: ask "append or replace?".
4. **Start a builder**, one fresh session, worktree and branch per task. With tsk in Herdr or
   Rex, set the assignee and base, then start: dispatch makes the worktree, its workspace or
   tab, and the agent. For `--env` the user signs the final notes: `tsk approve T12`.
   Else start it yourself, in Rex in your session
   (`rex window new -s "${REX_BLOCK:-$REX_SESSION}" … --focus=false`), with
   "T12: read `tsk list T12 --json`." Read its pane: dialogs can swallow prompts.
5. **Wait on a signal:** `review` or `blocked`. With tsk:
   `tsk watch T12 --once --json --compact --needs-you --immediate`, again on `timeout`. If
   `review_on` or your brief hands back `--on coordinator`, swap `--needs-you` for that.
   Answer: `tsk status T12 started --reply "…"`. Without tsk, have it message you.
6. **Review gate** on every change ([below](#review-gate)).
7. **Live test** it the way its user would ([below](#live-test)).
8. **Hand over:** `tsk edit T12 --on you` once both pass.
9. **Land** only with a grant: the user lands from the board (`m`) or with
   `tsk status T12 done --merge` (a PR, or a local merge with `pull_requests = false`). Never
   set done unasked.
10. **Clean up** after every land: `tsk clean T12` if dispatched, else close the session,
    `git worktree remove`, `git branch -D`.
11. **Report** ([below](#talking-to-the-user)).

Only the user can answer a question; move on. New bugs become tasks.

## The brief

- Verified context, `file:line` for each code claim.
- Numbered design decisions and out of scope.
- Required proof: a real end-to-end run, a seed script, and before and after runs.
- Standing rules: project rules, its branch only, checks before done, never merge, deploy, or
  print secrets. "Land it this project's way, don't merge it yourself, hand back."

## Review gate

1. An independent reviewer in a fresh session, with named focus areas. Never review your own
   builder's work if a reviewer exists.
2. Keep security, data loss, wrong public writes, main-path breakage, and anything cheap. Drop
   rare low-impact races, pure coverage asks, and unused paths. One-line reason each.
3. The builder fixes the kept list; the reviewer verifies. At most three passes, then list the
   rest.
4. Rebase a branch older than a merge before its review counts.

## Live test

- Tests, builds, and a builder's word aren't proof. Run the real feature on the real system.
- Cover the main path, key failures, and what must not change. Keep evidence in the pull
  request or task.
- If end to end cannot run, say what blocks it, and block or leave it unmerged.

## Unattended runs

Before the user leaves, ask once for access, settings, decisions, limits, and test setups,
and probe each access. While away, block on questions, hold anything irreversible or
outward-facing, and keep `HANDOFF.md` current.

## Talking to the user

- Short, with tables. Lead with what changed and what you need.
- Say what was tested, what not, what you dropped and why.
- A decision: state, problem, one recommendation, then the question.
- Put their steps last. No permission: stop and explain.

## Durable state

Refresh `HANDOFF.md` after every state change. Close only your finished sessions. Write each
correction as a rule in `AGENTS.local.md`, memory, or `HANDOFF.md`.
