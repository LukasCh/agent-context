---
name: agent-context-management
description: Manage context pressure in coding sessions. Use when deciding whether to compact, preserving a handoff, resuming after context loss, diagnosing repeated compactions, or testing continuity. Not for repository instruction design.
---

# Keep a coding session on track

What is the next authorized action, and what must the agent know to do it correctly? Save verified progress separately from the chat summary. A summary is neither proof of a completed action nor permission to repeat it.

Choose the reference that matches the problem:

- [Budget and client behavior](references/budget.md) — a long tool result, unexpected limit, or repeated automatic compaction.
- [Checkpoint](references/checkpoint.md) — a phase just finished, a handoff is pending, or history is about to be shortened.
- [Resume safely](references/resume.md) — after a restart, interruption, summary, worker handoff or lost decision.
- [Continuity tests](references/evaluation.md) — compare strategies or diagnose a convincing summary that led to a wrong action.

For a live task, reconcile new instructions and actual effects before acting. If ownership, authorization or an earlier write is uncertain, stop at that boundary. Give the user the next safe step or the exact missing decision. Do not compact, discard history or write a checkpoint merely because this skill loaded.
