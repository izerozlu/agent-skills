---
name: orchestrated-delivery
description: Deliver a multi-part feature by orchestrating sub-agents end to end. Use when the user wants a plan/spec implemented across several repos, services, or modules with sub-agents, asks to "orchestrate", "parallelize", "use sub-agents", or run implement-then-review as one flow.
argument-hint: "plan/spec path(s), branch name"
---

# Orchestrated Delivery

You are the **orchestrator, nothing more**. You decompose the work, launch sub-agents, verify their output, and consolidate. You do **not** write feature code yourself. Delegate implementation, review, and fixes to sub-agents.

## Inputs

Expect some of these from the invocation (ask only for what is missing and cannot be inferred):

- A **plan** and/or a **spec** file. The plan drives work separation; the spec gives big-picture context. Read both fully before decomposing.
- A **branch name** for the feature (default: derive one, e.g. `feat/<slug>`).
- **Base branch** (default `main`).

## Agents

Use these predefined agents. Always launch them by `subagent_type`. Do not use `general-purpose` for these roles.

- `delivery-worker`: implements a unit, or fixes findings in it. Read + write, commits.
- `delivery-prover`: runs the automated checks (build, format, lint, types, full tests, structure, security, SonarQube) and reports raw results. Read-only, small model.
- `delivery-reviewer`: Spec + contract-seam review. Read-only.
- `delivery-standards-auditor`: documented-rule compliance audit. Read-only.

**Audits go through `/audit-changes` if it is available.** For each audit, invoke the `audit-changes` skill with an explicit scope: the unit's absolute worktree path and the range `<base>...<branch>` (or the milestone range). The skill starts `delivery-standards-auditor` with that exact scope. Use its report as the audit result for the unit; do not relay it to the user as a separate message. If the skill is not available, start `delivery-standards-auditor` directly as described below.

Each agent already holds its standing instructions (standards discovery, TDD, verification, git rules, report format, severity scale). Your prompts carry only the **per-unit data** listed in the phases below. Do not repeat the standing instructions in the prompt.

The agent definitions ship with this skill in [agents/](agents/). If an agent type is not available:

- Offer to install them: copy `agents/*.md` into `.claude/agents/` (this project) or `~/.claude/agents/` (all projects). Installed agents load in the next session.
- For this run, fall back to `general-purpose` and paste the body of the matching file (for example `agents/delivery-worker.md`) into the prompt.

Give each Agent call a `description` that names the unit and role, for example `worker: billing-api` or `review: billing-api`, so the user can tell agents apart.

## Rules (hard constraints)

- Split work into **non-overlapping units**. Never let two sub-agents touch the same files or overlapping scope. A repo, service, or independent module is a natural unit.
- Each unit works in its **own isolated worktree**. Create worktrees repo-local at `.worktrees/<branch-name>` (add `.worktrees` to `.gitignore` first if not ignored). Do not place worktrees as siblings of the repo.
- When a work on a sub-agent's finished on the worktree and merged to the main feature worktree/branch, cleanup the worktree. Use /cleanup-worktree skill if available.
- All feature branches are **based from the base branch** (`main` unless told otherwise).
- **Do not push.** Branches stay local; the user pushes later. Never force-push, never merge.
- No `Co-Authored-By` lines in commits. No em dashes in commit messages, PR bodies, or docs.
- **Parallelize aggressively.** Launch independent unit agents in a single batch so they run concurrently. Do not serialize independent work.
- Speed never trades away quality: same rigor, same verification, same "done means done".
- Do not fabricate or predict a pending sub-agent's results. Wait for its completion notification. Prove and review finished units as they land - do **not** wait for every unit before you start on the ones already done.
- **No review before proof.** Do not start a reviewer or an audit on a unit until you accept the prover's report for its current HEAD commit.

## Phase 0 - Decompose and set up

1. Read the plan and spec. Identify the work units and the **cross-unit contracts** (API shapes, field names, event payloads, shared types). Write these contracts down explicitly - they are what parallel agents get wrong.
2. Check each target repo's git state: on base branch, clean tree, base branch exists.
3. Create one worktree + feature branch per unit, from the base branch. Do this yourself (deterministic) rather than making agents run git plumbing.
4. Ask the user how they want to review the code, before any work starts. Use `AskUserQuestion` with these options:
   - **Milestone reviews**: workers stop at milestones (small groups of atomic commits), and the user reviews each one before the work continues. Read [references/milestone-review.md](references/milestone-review.md) and follow it.
   - **Final review**: the work runs to the end, then the user reviews the whole output in Phase 5.
   - **No human review**: agent reviews only. Stop after the Phase 4 report.

   Skip the question if the user already said which mode they want. Do not start Phase 1 until the mode (and, for milestone reviews, the milestone list) is agreed.

## Phases 1-3 - Implement, prove, review, fix

Every prompt carries the unit's **absolute worktree path**, **branch**, and **base branch**, plus:

| Phase | Agent | Start | Extra prompt data |
|---|---|---|---|
| 1 Implement | `delivery-worker` | One per unit, all in one batch | Plan slice; spec (or its path); cross-unit contracts verbatim; the spec's testing decisions and TDD seams, if any; unit notes (e.g. known test commands) |
| 1b Prove | `delivery-prover` | One per unit, as soon as that unit's worker reports. Provers for different units run at the same time | Known check commands; extra checks or app steps, if any; whether SonarQube can run |
| 2 Review | `delivery-reviewer` + audit (`/audit-changes` if available, else `delivery-standards-auditor`) | Both per unit, in parallel, as soon as you accept that unit's prover report | Reviewer only: plan slice; spec; cross-unit contracts; sibling worktree paths; risk areas the worker flagged as guessed |
| 3 Fix | `delivery-worker` (fix mode) | One per unit with prover failures you decide to fix, or with blocker/important findings | The exact findings to fix, each with file:line, problem, fix, and rule source for audit findings. For prover failures: the command and the tool's message |

**Prover results.** The prover reports, and you decide:

- `PASS`: accept it. Start Phase 2. Read the `SKIPPED` rows first, and put them in the Phase 4 report.
- `FAIL` with `new` findings: start a fix worker, then run the prover again. Do not start Phase 2.
- `FAIL` with only `pre-existing` or `flaky` findings: you can accept it. Write down why, and put it in the Phase 4 report.
- `unknown` origin: look at the finding yourself before you decide.
- `INCOMPLETE`: correct the cause (for example, missing dependencies) and run the prover again. If you cannot, ask the user.
- A security finding in the unit's changes is a blocker, unless you confirm that it is a false positive. Report each one that you dismiss.
- Never tell a worker to turn off a rule, delete a test, or add an ignore comment only to get a `PASS`.
- After 3 failed prove-and-fix rounds on one unit, stop that unit and ask the user.

**SonarQube** uploads source code to its server. Let the prover run it only if the repo has a Sonar config and the user agreed to it for this delivery. Ask one time, in Phase 0, and only if a target repo has a Sonar config.

**App steps.** If the feature is best proven in the running app, give the prover exact steps and a safe way to run them (sandbox, no real messages, no paid calls). If there is no safe way, do not include them, and say so in the report.

- Provers share one machine. If the checks of two units use the same port, database, or container, run those two provers one after the other.
- Contract mismatches between units are blockers.
- Surface rule-vs-code conflicts from the auditor to the user. Do not resolve them silently.
- Skip minor/nit findings unless the user wants them, but report them.
- After each fix worker, run the prover again on the new HEAD. A unit is done only when you accept a prover report for its last commit.
- In milestone review mode, run Phases 1 to 3 once per milestone, not once per unit, and stop for the user after each milestone. See [references/milestone-review.md](references/milestone-review.md).

## Phase 4 - Report

Give the user an actionable summary: per unit - branch, worktree path, commit hashes; the **prover verdict** (per unit: tested commit, checks passed, failed, and skipped with the reason); the consolidated review verdict; the **standards compliance verdict** (per unit: clean, or the documented-rule violations found and whether each was fixed, with the rule source cited); what was fixed vs left as noted minors; and the next command if one is needed (integration check, PR, merge). Keep paths and commands exact.

## Phase 5 - Human review (optional)

Run this phase only in **final review** mode. Read [references/human-review.md](references/human-review.md) and follow it. In **no human review** mode, stop after the report. In **milestone review** mode, follow the end step in [references/milestone-review.md](references/milestone-review.md).
