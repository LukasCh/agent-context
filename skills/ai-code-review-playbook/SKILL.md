---
name: ai-code-review-playbook
description: Design, tune and evaluate AI code review systems. Use for reviewer prompts, verifying candidate defects, tracking findings across revisions, false closures and review quality. Not a replacement for the project's ordinary PR review process.
---

# Separate finding, verification and repair

A plausible finding is a hypothesis. A code change in response is not proof of repair. Distinguish what the reviewer detected, what an independent check supports and what the later revision actually fixes.

Choose the reference for the decision:

- [Review design and rollout](references/design.md) — a new pipeline, incremental reviews, access, cost or approval policy.
- [Find and challenge defects](references/findings.md) — candidate evidence, prompts, independent refutation, ranking and uncertainty.
- [Verify a repair](references/repair.md) — a quiet follow-up, weakened tests, intermittent failures or compatibility claims.
- [Measure review quality](references/metrics.md) — historical replay, false positives, missed defects, reviewer comparisons and operating metrics.

State the revision and scope, evidence supporting the recommendation and what remains unchecked. If evaluating a pipeline, name the baseline and the error the proposed change should reduce. Keep commenting, changing code, approving and merging separate; this skill grants none of those actions.
