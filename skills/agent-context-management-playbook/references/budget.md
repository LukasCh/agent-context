# Choose a compaction trigger

A phase boundary is a chance to record what was verified. Whether to shorten the conversation is a separate decision. A short test result and a repository-wide trace may need different policies at the same occupancy.

## Reconstruct the limit

For the client version, provider, model and configuration under study, identify the effective request cap and the denominator on the meter. Distinguish the start of background work, a blocking pause, a manual request and actual overflow.

Check whether the client summarizes locally or the provider manages compaction. A local prompt setting may not affect the remote path. Verify the supported recovery route; a failure does not authorize sending history to another provider.

For example, [OpenCode 2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0) capped larger Claude windows at 432,000 tokens **before** applying the reserve. In the [worked example](https://github.com/anomalyco/opencode/pull/69198), a 15% reserve puts the automatic trigger at 367,200 instead of 850,000 for a 1M window. Windows at or below the cap and manual compaction were unchanged. Check plugin opt-outs, `limit.context` and `compaction.buffer`. This is not a recommended threshold.

## Test a next-action budget

Estimate the space for the next tool result, reasoning and reply. Count instructions, schemas, history, attachments and reserves once. If output limits or reserves are already reflected in the usable input budget, do not subtract them again. Use a range when result size is uncertain.

| Situation | Candidate policy | Failure to look for |
|---|---|---|
| A tightly coupled step still fits | Leave history alone. | A needless summary interrupts the step or loses a flag. |
| A single payload dominates | Keep a relevant excerpt and an authorized retrieval path. | The omitted evidence cannot be recovered. |
| Essential history and the next step cannot fit | Protect the [checkpoint](checkpoint.md) and recent inputs, then summarize older dialogue. | A correction or unresolved call disappears. |
| The next request immediately fills up again | Inspect repeated schemas, instructions, attachments and replayed outputs. | Repeated summaries consume time without advancing the task. |

Compare with the current trigger under the same deadline. Count unused background summaries, cache reuse after prefix changes and total elapsed time, not just visible waiting. A practitioner’s [working range](https://www.humanlayer.dev/blog/advanced-context-engineering) is a heuristic, not evidence of an optimum.

## Define a stop condition

If summarization fails, keep the previous state recoverable. Distinguish rebuilding oversized input from retrying a tool that may already have acted. If successive summaries make no progress, test a fresh session with verified state and open obligations instead of an unbounded retry loop. See [recovery rules](resume.md).
