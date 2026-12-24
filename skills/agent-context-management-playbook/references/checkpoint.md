# Design a checkpoint that survives a summary

A checkpoint records verified progress. A summary condenses the conversation. [Horthy's account](https://www.humanlayer.dev/blog/advanced-context-engineering) describes updating the plan after verifying an implementation phase. That practice does not require summarizing every phase or introducing a new memory store.

## Choose a representation by what could go wrong

| Preserve | Representation to test | Failure it addresses |
|---|---|---|
| Latest correction, open question, pending message, unresolved call and recent result | Bounded recent exchanges with exact wording and call IDs | A new constraint vanishes or a result is paired with the wrong call. |
| Goal, owner, scope, approvals, decision, rationale and next permitted action | Short decision record including rejected alternatives and stop conditions | A plausible summary revives an abandoned plan or expands permission. |
| Checkout, revision, changed files, commands, flags, selected tests, errors and outcomes | Copy identifiers mechanically into the approved record. Separate verified, failed, untested, blocked and hypothetical claims. | “Exited successfully” becomes “the affected tests passed.” |
| Large logs, diffs, media and older dialogue | Stable authorized reference, short excerpt and a reason to retrieve it | A needed detail is absent or recoverable only by the sender. |

**Example:** “The test command exited zero but selected no tests. The export path changed. Check the filter before declaring the fix verified. Staging still needs approval.” The command and its output belong with the check, not in a paraphrase.

Specify who may read the evidence. A proposed checkpoint must not copy secrets or grant access to new recipients. Verify the locator in the receiving context and mark omissions explicitly.

## Keep the record distinct from retrieval

In [Srivastava's study](https://arxiv.org/html/2611.39334v1), summary text contained 2 of 174 exact answers. The input including recent messages and reattached files contained 11. With a searchable record but no summary, the agent answered 94% of **309 mixed exact and gist questions**. That is performance with retrieval, not retention. The data came from four engineers; the result does not establish a universal search strategy.

Planning gave a different result. At 38 points, one of Sonnet's three proposed actions matched one of the first five actual actions in 38/38 plans with full post-compaction input versus 32/38 with the record alone. An earlier 21-point pilot using just the summary tied the record-only condition. The larger comparison does not isolate a summary effect, and the proposed plans were not executed.

Test the same searchable evidence with and without a short decision cue. Add a later correction to both variants. Check whether the agent found the right passage, applied the correction and chose the right next action.

## Test the handover

A candidate design builds the replacement separately, reconciles intervening events in order, validates it and switches atomically. Reject partial output on failure. Simulate a user redirect during generation, a late result, a restart and a newest message larger than the entire retained allowance. Inspect the first request after the switch. An oversized instruction must not silently lose its decisive clause.
