---
name: cleanup-worktree
description: Safely remove a finished feature's local git worktree and local branch after the work is pushed or merged. Use when the user says the work is done and asks to "clean up", "remove the worktree", "delete the local branch", or tidy up after an MR/PR.
argument-hint: "branch name and/or repo path (optional, inferred from the session)"
---

# Cleanup Worktree

Remove the local worktree and the local branch of a finished feature. Never lose work: check first, delete second. Do not delete anything on the remote.

## Inputs

- **Repo**: the git repo that holds the worktree. In a multi-repo workspace this is the service repo (for example `repos/<service>`), not the workspace root.
- **Branch**: the feature branch. Infer it from the session or from `git -C <repo> worktree list`. Ask only if more than one candidate fits.
- **Base branch**: default `main`.

If more than one worktree or branch could match, list them and ask which one. Never clean up a branch the user did not name or work on in this session.

## Steps

### 1. Find the worktree

```bash
git -C <repo> worktree list
```

Note the worktree path for the branch (convention: `<repo>/.worktrees/<branch-name>`). If the session's working directory is inside that worktree, use absolute paths with `git -C <repo>` for everything below. Do not run commands from inside the worktree you remove.

### 2. Safety checks (stop on any failure)

```bash
git -C <worktree> status --short          # must be empty
git -C <repo> fetch -q origin
git -C <repo> rev-parse <branch> origin/<branch>
git -C <repo> branch --merged <base> | grep -x "  <branch>"   # optional, for -d
```

- **Dirty tree** (modified or untracked files that are not ignored): stop. Show the files and ask the user.
- **Unpushed work**: the local SHA must equal `origin/<branch>`, or the branch must be merged into `<base>`, or a merged MR/PR must have the local SHA as its head (see below). If not, stop and tell the user. Do not push unless the user asks.
- **No remote branch and not merged**: check the MR/PR history before you stop. A squash merge or a deleted source branch makes `git branch --merged` and `origin/<branch>` fail, but the work is safe on `<base>`.

#### Check MR/PR history

Do this when the local SHA does not equal `origin/<branch>` and the branch is not in `git branch --merged <base>`. Also do it when there is no worktree, only a local branch.

GitLab (`glab`):

```bash
cd <repo>
glab mr list --merged --source-branch <branch>
glab api projects/:id/merge_requests/<iid> | python3 -c "import json,sys;d=json.load(sys.stdin);print(d['sha'],d['squash'],d['merge_commit_sha'],d['squash_commit_sha'],d['merged_at'])"
```

GitHub (`gh`):

```bash
gh -R <owner>/<repo> pr list --state merged --head <branch> --json number,headRefOid,mergeCommit,mergedAt
```

- **Safe**: a merged MR/PR has head SHA (`sha` / `headRefOid`) equal to the local branch SHA, and the merge or squash commit is on `origin/<base>` (`git -C <repo> merge-base --is-ancestor <commit> origin/<base>`). Delete with `-D` in step 4.
- **Partly safe**: the local branch has commits after the MR/PR head (`git -C <repo> log --oneline <mr-head-sha>..<branch>` is not empty). Stop. Show those commits and ask.
- **No merged MR/PR**: stop, as above.

Report the MR/PR number, title, merge date, and the squash or merge commit on `<base>`.

### 3. Remove the worktree

```bash
git -C <repo> worktree remove <worktree-path>
```

Do not use `--force`. If git refuses, report why and ask. Ignored files (for example a `node_modules` symlink) do not block the removal.

### 4. Delete the local branch

- Merged into `<base>`: `git -C <repo> branch -d <branch>`
- Not merged, but step 2 confirmed the local SHA equals `origin/<branch>`, or equals the head SHA of a merged MR/PR: `git -C <repo> branch -D <branch>`

Never delete the base branch, any other branch, or the remote branch (unless the user asks for the remote branch explicitly).

### 5. Tidy up

```bash
git -C <repo> worktree prune
git -C <repo> worktree list
git -C <repo> branch
```

- Undo session-local changes made for the worktree, for example lines added to `<repo>/.git/info/exclude` (it is shared by all worktrees). Remove only lines you know this session added.
- A branch with a slash (`feat/x`) leaves an empty parent directory (`.worktrees/feat`). Remove it only if it is empty (`rmdir`, never `rm -rf`). If a safety check blocks the removal, leave it and tell the user the exact path.
- Do not touch other worktrees in `.worktrees/`.

### 6. Report

Tell the user, in short lines:

- the worktree path removed
- the branch deleted, with its last SHA (so it can be restored with `git branch <branch> <sha>`)
- that the remote branch still exists (if it does)
- anything left behind and why (for example an empty directory)
