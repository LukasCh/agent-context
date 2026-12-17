---
name: agent-workflow-playbook
description: Design or troubleshoot coding-agent workflows, decide whether to delegate, evaluate harness changes or compare model upgrades. Use for workflow-level decisions, not ordinary coding tasks, live session recovery, or PR review design.
---

# Design a workflow around an outcome

State what must change, what must stay true, how to check both and when to stop. Start with one agent and the existing tools unless a real control or approved process requires otherwise. A proposed architecture is not evidence that more roles are needed.

Read only the relevant reference:

- [Outcome and handoff](references/outcome.md) — a new workflow, migration, software factory or ambiguous ticket.
- [Failure diagnosis and controls](references/diagnosis.md) — a false pass, early stop, repeated mistake, or a proposed extra step.
- [Delegation](references/delegation.md) — parallel work, independent verification, handoffs or collapsing an existing hierarchy.
- [Evaluation and upgrades](references/evaluation.md) — model changes, skill experiments, autonomous optimization, cost and delivery quality.

Return the smallest change worth testing, the baseline and what result would reverse your recommendation. Separate observations from hypotheses. Designing a workflow does not authorize implementation, delegation, publishing, changes to limits or paid runs.
