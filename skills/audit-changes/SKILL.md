---
name: audit-changes
description: Audit the latest changes in a repo against the repo's own documented standards, with the delivery-standards-auditor agent from orchestrated-delivery. By default it audits uncommitted changes, or, if there are none, the commits from the last 24 hours. Use when the user asks to "audit my changes", "audit the latest changes", "check today's commits against the standards", or names a commit range, branch, or timeframe to audit.
argument-hint: "scope to audit (optional): a commit, range, branch, or timeframe such as 'last 3 days'"
---

# Audit Changes

Run a standards audit on the latest changes. The audit is done by the `delivery-standards-auditor` agent. This skill only picks the scope, starts the agent, and relays its report. It is **read-only**: do not edit, stage, or commit.

## Called by another skill

Other skills (for example `orchestrated-delivery`) can call this skill with an explicit repo or worktree path and a scope. Then:

- Use that path as the repo (`git -C <path>`) and that scope. Skip the defaults.
- Still do step 2, but return the scope line in the report instead of a separate message.
- Return the report to the caller. Do not offer to fix anything.

## 1. Pick the scope

If the user names a scope, use it and skip the defaults. Examples:

| User says | Scope | Diff command |
|-----------|-------|--------------|
| a commit `<sha>` | that commit | `git show <sha>` |
| a range `A..B` | that range | `git diff A..B` |
| a branch `<branch>` | branch vs base (default `main`) | `git diff <base>...<branch>` |
| a timeframe ("last 3 days", "since Monday") | commits in that window | see default 2, with that window |
| "staged only" | staged changes | `git diff --cached` |

Otherwise use the defaults, in this order:

1. **Uncommitted changes.** Run `git status --porcelain`. If it shows anything, the scope is the working tree vs `HEAD`: `git diff HEAD` plus the untracked files from `git ls-files --others --exclude-standard`.
2. **Last day's commits.** If the tree is clean, take the commits from the last 24 hours on the current branch:

   ```bash
   git log --since="24 hours ago" --format='%H %ad %s' --date=iso
   ```

   The scope is the oldest of these commits through `HEAD`: `git diff <oldest>^..HEAD` (if `<oldest>` is the root commit, use `git show` per commit instead).

If the scope is empty (clean tree and no commits in the window), say so with the exact window and stop. Do not widen the window by yourself; offer a wider one instead.

## 2. Tell the user the scope

Before you start the agent, state in one or two lines what you audit. Always give the timeframe with exact times:

- `Auditing uncommitted changes in <repo> (working tree vs HEAD <short-sha>), N files.`
- `No uncommitted changes. Auditing commits from the last 24 hours (<start ISO time> to <now ISO time>) on <branch>: N commits, <oldest-short>..<newest-short>.`
- For a user scope, repeat it back in the same form.

## 3. Start the auditor

Use the `delivery-standards-auditor` sub-agent. Its definition ships with the `orchestrated-delivery` skill at `orchestrated-delivery/agents/delivery-standards-auditor.md`.

If that agent type is not available:

- Offer to install it: copy the file into `.claude/agents/` (this project) or `~/.claude/agents/` (all projects). It loads in the next session.
- For this run, use `general-purpose` and paste the body of that file into the prompt.

The agent's own steps assume a worktree, branch, and base branch. Give it the exact scope instead, so it does not guess. The prompt must contain:

- **Repo path**: absolute path of the repo root.
- **Scope**: the one-line scope statement from step 2.
- **Diff command(s)**: the exact commands from step 1 (with `git -C <repo>`), used in place of its step 1.
- **Commit list** (for commit scopes): the `git log` output, so it can check commit-message rules. For uncommitted changes, tell it there are no commits to check.
- **Untracked files** (for uncommitted scope): list them and tell it to read them in full.
- A reminder: read-only, report in its normal format, end with `clean` or `N violations`.

Run one agent. For a very large scope (for example, many repos or more than ~50 files across unrelated areas), split by non-overlapping directories and run one agent per part in parallel, then merge the reports.

## 4. Report

Relay the agent's report to the user. Do not drop findings, and do not add your own unverified findings.

- Start with the scope line from step 2.
- Then the violations, most severe first, each with rule (file:line), offending code (file:line or commit), and fix.
- Then the **conflicts** (rule vs existing code) as a separate list. Do not resolve them.
- End with the verdict.

Do not fix anything unless the user asks. If they ask, make the fixes in a separate step, and commit with the `commit-work` skill.
