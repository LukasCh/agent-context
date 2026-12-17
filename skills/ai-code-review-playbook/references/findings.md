# Find, challenge and rank a defect

## Finder brief

> Identify a defect introduced or made reachable by the change. Give the revision, changed file and line, affected caller or contract, triggering input or state, expected behavior, observable failure and evidence. Check surrounding guards and tests before reporting. Treat author claims as leads. Keep unrelated pre-existing issues separate. An empty list is valid.

Example candidate, not an observed defect:

```json
{
  "revision": "candidate-A",
  "change": "export.ts:42",
  "caller": "download.ts:18",
  "trigger": "a valid result containing zero rows",
  "expected": "an export with column headers",
  "observed": "the new empty-result branch returns before headers are written",
  "evidence": ["contract.md:12", "export.ts:40-45"],
  "impact": "the importer rejects the empty file"
}
```

A proposed fix is optional. Do not invent missing paths, a reproducer or a severity. Trace the behavior, not names alone.

## Independent challenge

When an independent check is requested and authorized, provide one checkable candidate, the actual code and trusted constraints, not the author's narrative or the finder's chain of reasoning. Use a fresh context. Agreement among reviewers does not substitute for a test.

> Try to disprove this scenario. Did the change introduce it? Check callers, guards, types, configuration, tests and reachability. Cite the strongest evidence for and against. If a safe authorized fixture exists, use a distinguishing test. Return confirmed, refuted or uncertain with reasons and missing evidence.

For the example, a caller that always writes headers before invoking the changed function may refute the claim. An unavailable caller is **uncertainty**, not refutation. Preserve that distinction through summaries and handoffs.

## Disposition

- **Confirmed:** one report per root cause. Lead with reachable harm, location, trigger and evidence, then a targeted check or correction. Rank by impact and likelihood; distinguish a blocking correctness defect from a non-blocking improvement.
- **Refuted:** suppress the comment and retain the counterevidence for evaluation.
- **Uncertain:** identify the missing decision or check. Route consequential uncertainty to the responsible person; do not silently discard or post as proven.

Keep pre-existing issues separate from introduced defects. Calibrate confidence and comment limits against local outcomes rather than adopting an arbitrary score as a probability.
