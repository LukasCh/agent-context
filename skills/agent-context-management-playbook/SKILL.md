---
name: agent-context-management-playbook
description: Design or evaluate context policies for coding agents. Use for questions about compaction triggers, checkpoint formats, recovery rules and continuity tests. Not for live requests to compact a conversation, write a handoff or resume work.
---

# Agent context management playbook

What should the agent do on the first turn after a summary? Start with a decision the policy must protect. For example, a test command finished while the user changed the scope. The next agent needs both the result and the correction. A shorter transcript alone tells you little about either.

Use this playbook for “How should our agent handle late results during compaction?” Leave “compact please” and “continue where we left off” to the client's normal workflow.

Read only the reference needed for the decision:

- [Budget and triggers](references/budget.md): What will fit, and when would a summary help?
- [Checkpoint format](references/checkpoint.md): Which details need exact records, and how should late events be handled?
- [Recovery rules](references/resume.md): What resumed, who owns the work and is another action safe?
- [Continuity tests](references/evaluation.md): Did the change preserve successful work, decisions and constraints at an acceptable cost?

Separate observed behavior from the proposed rule. Give a case where the rule helps, a case where it should do nothing and a result that would rule it out. A design question does not authorize changing a live session, storing history or running experiments.
