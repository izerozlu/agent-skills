# agent-skills

A personal collection of agent skills
for wrapping up and delivering features. They install as **standalone skills**,
so you invoke them by their bare names, `/finalize-feature`,
`/generate-feature-documentation`, `/orchestrated-delivery`, with no plugin
prefix.

## Skills

| Skill | What it does |
|-------|--------------|
| `finalize-feature` | Wrap up a completed feature: document the uncommitted diff under `docs/features/`, then commit everything in logical thematic groups. |
| `generate-feature-documentation` | Inspect uncommitted changes and write a concise feature-status doc under `docs/features/`, without committing. |
| `orchestrated-delivery` | Deliver a multi-part feature by orchestrating sub-agents: implement units in parallel in isolated worktrees, run the automated checks with a separate prover agent, review and standards-audit each unit as it lands (through `audit-changes` if installed), fix the important findings, then report. Asks up front how you review: at milestones (small groups of atomic commits), once at the end, or not at all. |
| `commit-work` | Rules for every git commit, by you or a sub-agent: explicit staging, one logical change per commit, the repo's message format (default `<type>(<topic>): <brief>`), and branch safety. |
| `audit-changes` | Audit the latest changes against the repo's own documented standards with the `delivery-standards-auditor` agent. Default scope: uncommitted changes, or if none, the last 24 hours of commits. States the timeframe it audits. You can name another scope (commit, range, branch, timeframe). |
| `cleanup-worktree` | Safely remove a finished feature's local worktree and local branch after the work is pushed or merged. Checks for dirty or unpushed work first, and never touches the remote. |

`finalize-feature` runs a single wrap-up flow (document, then commit in logical
groups). `generate-feature-documentation` runs only the document step.
`orchestrated-delivery` is a separate flow for delivering a plan or spec across
several repos, services, or modules with sub-agents. `commit-work` applies to
every commit, and `cleanup-worktree` tidies up after the MR/PR is done.

## Install

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI. No clone
is needed. It finds every `SKILL.md` under `skills/`, detects the coding agents
on your machine (Claude Code, Codex, Gemini CLI, Cursor, Cline, Copilot,
opencode, and more), and asks where to install:

```bash
# list the available skills
npx skills add izerozlu/agent-skills --list

# install all of them (interactive: pick agents)
npx skills add izerozlu/agent-skills

# install one skill only
npx skills add izerozlu/agent-skills --skill finalize-feature

# no prompts: every skill into every detected agent
npx skills add izerozlu/agent-skills -y
```

Restart the affected agents after installing so they pick up the new skills, then
invoke them:

```
/finalize-feature
/generate-feature-documentation
/orchestrated-delivery
/commit-work
/audit-changes
/cleanup-worktree
```

Claude also triggers a skill automatically when your request matches its
description (for example, "finalize this feature").

## Install via your coding agent

Want the agent you're already talking to install these for you? Copy the block
below into its conversation. The `-y` flag makes the CLI fully non-interactive,
which is what lets an agent run it unattended:

```text
Please install the agent-skills feature-wrap-up skills by running:
npx skills add izerozlu/agent-skills -y
This installs every skill into every coding agent detected on this machine. When it finishes, restart so the new skills load.
```

## Updating

Re-run the same install command. The CLI re-downloads the latest skill files:

```bash
npx skills add izerozlu/agent-skills -y
```

## Manual install

If you prefer not to use the CLI, copy any skill folder straight into an
agent's skills directory (for Claude Code that is `~/.claude/skills`):

```bash
cp -R skills/finalize-feature ~/.claude/skills/
```

## Sub-agents for orchestrated-delivery

`orchestrated-delivery` uses four Claude Code sub-agents: `delivery-worker`,
`delivery-prover`, `delivery-reviewer`, and `delivery-standards-auditor`. Their
definitions ship inside the skill at `skills/orchestrated-delivery/agents/`. The `skills` CLI
installs the skill folder but does not register the agents, so copy them into an
agents directory:

```bash
# all projects
mkdir -p ~/.claude/agents
cp skills/orchestrated-delivery/agents/*.md ~/.claude/agents/

# one project only (run from that project's root)
mkdir -p .claude/agents
cp /path/to/agent-skills/skills/orchestrated-delivery/agents/*.md .claude/agents/
```

If you installed with `npx skills`, copy them from the installed skill folder
instead, for example `~/.claude/skills/orchestrated-delivery/agents/`.

`audit-changes` uses `delivery-standards-auditor` too, so install the agents for
it the same way.

Restart Claude Code so the agents load. If they are missing, the skill offers to
install them and, for that run, falls back to general-purpose sub-agents with the
same instructions.

## Repository layout

```
agent-skills/
└── skills/
    ├── audit-changes/SKILL.md
    ├── cleanup-worktree/SKILL.md
    ├── commit-work/SKILL.md
    ├── finalize-feature/SKILL.md
    ├── generate-feature-documentation/SKILL.md
    └── orchestrated-delivery/
        ├── SKILL.md
        ├── agents/          # delivery-worker, -prover, -reviewer, -standards-auditor
        └── references/      # human-review.md, milestone-review.md
```

## License

[MIT](LICENSE) © İzer Özlü
