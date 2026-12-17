# Milestone review mode

Use this mode when the user picks **milestone reviews** in Phase 0. The user reviews small groups of commits while the work runs. They do not review the whole feature at the end.

The commit rules do not change: atomic commits, the repo's commit format, no push.

## Plan the milestones (Phase 0)

1. Split each unit into **milestones**. A milestone is a small group of atomic commits (about 2 to 6) that the user can review in one sitting. Each milestone must leave the branch green (build, lint, tests pass).
2. Good stop points: a contract is in place (route, event, schema), a removal is done, a step of a pipeline is complete, a risky area is done.
3. Put contract-producing milestones first, so the user reviews a contract before other units build on it.
4. Show the milestone list per unit to the user. Let them add, merge, split, or move milestones before the start.
5. Ask how the units run. Give these options and recommend one:
   - **One unit at a time**, in deploy order. One stop at a time. Slowest, calmest.
   - **All units in parallel, with a queue.** Stops wait in a queue, and you show them one by one. Fastest, but stops can pile up.
   - **Contracts first, then parallel.** The unit that owns the shared contracts runs first, until its contract milestones pass review. Then the other units run in parallel with a queue. Usually the best choice when units depend on one unit's contracts.
6. Write the milestone list into the review state file (see below) before you start.

## Loop per milestone

1. **Implement.** Launch (or continue, with `SendMessage`) the unit's `delivery-worker`. Give it only the current milestone: its scope, the plan slice for it, and the contracts. Tell it to stop and report when this milestone is committed. Continue the same worker for the next milestone, so it keeps its context.
2. **Prove, then agent review.** Run `delivery-prover` on the milestone's commit range (Phase 1b rules apply). When you accept its report, run `delivery-reviewer` and the audit (`/audit-changes` with the milestone range as scope if available, else `delivery-standards-auditor`) in parallel on the milestone's commit range only (`<previous stop commit>..HEAD`), not the whole branch.
3. **Fix.** Run a `delivery-worker` in fix mode for blocker and important findings (Phase 3 rules apply). Fixes are new commits in the same milestone. Run the prover again after each fix, also after fixes from user feedback.
4. **Human stop.** Show the user:
   - the unit, the milestone name, and the commit range;
   - the commits (hash and subject);
   - a short summary of what changed and why;
   - the prover verdict and the agent review verdict, what was fixed, and the minors that are left;
   - the exact commands to look at it, for example `git -C <worktree> log --oneline <from>..<to>` and `git -C <worktree> diff <from>..<to>`.
5. **User feedback.** The user says **go**, or gives comments.
   - On comments: run a fix worker with the comments verbatim, then show the new commits. Repeat until the user says go.
   - On a review file: see [Review file](#review-file) below.
   - On go: mark the milestone done in the state file and start the next one.
6. A worker can also stop early when it finds a better review point than the plan. Accept it, and adjust the next milestones in the state file.

Do not start the next milestone of a unit before the user says go on the current one. In parallel modes, other units can continue while one unit waits for the user.

## Review file

The user can give feedback in a **review file** instead of in chat. The review file is only for communication between the user and the agent. It is never part of the delivered work.

1. **Find it.** At each user feedback step, look at the last commit of the milestone's worktree or branch (`git -C <worktree> show --stat HEAD`). If that commit was made by the user (not by a worker) and only adds or changes a review file (for example `REVIEW.md`), use that file as the user's feedback for this milestone.
2. **Fix.** Read the file. Run a fix worker with its comments verbatim. Tell the worker that the review file and its commit are not part of its scope: do not edit, stage, or commit the review file. Fixes are new commits on top.
3. **Remove it.** After the fixes are in, undo the review commit and remove the review file:
   - Make sure the worktree is clean (`git -C <worktree> status --porcelain` is empty).
   - Make a backup branch at the current HEAD: `git -C <worktree> branch backup/<branch>-<short-review-commit>`. If this fails, stop and ask the user. Do not overwrite an existing backup. Never push the backup branch. Only the user decides when to delete it.
   - Show the user the review commit (hash and subject), the backup branch name, and the rebase command below. Ask if you can run it. Do not rebase before the user says yes. If the user says no, leave the history as it is and ask how to continue.
   - Drop only the review commit and keep the fix commits: `git -C <worktree> rebase --onto <review-commit>^ <review-commit>`.
   - Make sure the review file is gone from the worktree and from the branch history of this milestone (`git -C <worktree> log --oneline <from>..HEAD -- <review-file>` is empty).
   - If the rebase has a conflict, run `git -C <worktree> rebase --abort` and ask the user. Do not resolve it yourself.
4. **Report.** Show the new commits as in the human stop. Commit hashes change after the rebase, so update the commit range in the state file.

When the milestone review is done (the user says go), the review file must not exist in the worktree or on the branch. Each milestone gets its own new review file. Never carry a review file over to the next milestone.

## Review state file

Use the same file as [human-review.md](human-review.md) (location, gitignore, resume rules). Add a **Milestones** section:

```markdown
## Milestones
Status: `[ ]` not started, `[>]` in progress, `[r]` waiting for user review, `[!]` user comments being fixed, `[x]` approved.

### <unit>
1. `[x]` <milestone name>. Commits: <from>..<to>.
2. `[r]` <milestone name>. Commits: <from>..<to>. Feedback: <user's words, if any>.
3. `[ ]` <milestone name>.
```

Update the file at each status change, before you do anything else.

## Task tracking

If available, use the agent's task tracking or similar features to keep track of the milestone reviews. Make one task per milestone, and update it at each status change. The review state file stays the source of truth. If the two do not agree, follow the state file.

## End

When all milestones are approved, give the Phase 4 report. Skip Phase 5, because the user already reviewed every milestone. Ask once if they want a final pass over the whole branch. If yes, follow [human-review.md](human-review.md).
