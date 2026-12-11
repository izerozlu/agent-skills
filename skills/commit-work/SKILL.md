---
name: commit-work
description: Use whenever a git commit is being made, in any repo, by you or a sub-agent. Sets staging, commit scope, message format, and branch safety rules.
---

# Commit Work

Apply these rules to every commit.

## Staging

- Name files explicitly in `git add`. Never `git add -A` or `git add .`.

## Scope

- One commit is one minimal work package: one logical change, complete on its own.
- Build, lint, and tests pass at that commit.
- Tests go in the same commit as the code they test.
- Do not mix refactor, format, and behavior changes in one commit.

## Message format (first match wins)

1. The format the repo documents (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, or a commitlint config).
2. The format that recent commits use (`git log --oneline -20`).
3. The default below.

Default subject: `<type>(<topic>): <brief explanation>`, at most 72 characters.

- `type`: one of `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `style`, `build`, `ci`.
- `topic`: the area the commit touches (module, service, or feature), lowercase, short.
- `brief explanation`: imperative mood, lowercase start, no trailing period.
- Add a body only when the "why" is not obvious.

Example: `fix(auth): reject expired refresh tokens`

## Safety

- Never commit to, push to, or merge into `main`/`master`. If on one, make a branch first.
- Never force-push. Never merge.
- No `Co-Authored-By` lines.
- No em dashes in commit messages.
