---
name: agentic-development-setup-playbook
description: Set up or audit a repository for coding agents. Use for clean bootstrap, AGENTS.md and skill discovery, test selection, workspace isolation, tool permissions and CI controls. Not for recovering a running session.
---

# Make a repository usable by a coding agent

Can an agent start clean, discover the right constraints, verify the result and stay within its authority? Identify the target repository, client, working directory and task before recommending changes. An audit is read-only. Do not install dependencies, run untrusted setup, change permissions or edit files on the strength of this skill.

Choose the relevant reference:

- [Readiness and topology](references/readiness.md) — a new or existing project, monorepo, multiple repositories, build and test feedback.
- [Repository instructions](references/instructions.md) — write, shorten, scope or evaluate instruction files.
- [Skills and tools](references/skills.md) — decide what loads on demand, how it triggers and where requirements are enforced.
- [Isolation and permissions](references/isolation.md) — worktrees, shared runtimes, trusted configuration, CI, hooks and unattended jobs.
- [Audit checklist](references/audit.md) — full review or selected control IDs.

Report evidence for the observed revision. Distinguish a failed check from one you cannot verify. Prioritize a specific failure and its smallest correction over a generic readiness score.
