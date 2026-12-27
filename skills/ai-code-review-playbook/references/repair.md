# Did the original failure go away?

Keep a stable record of the finding: original revision, changed path, rule or test, trigger, expected result and failure fingerprint. Reconcile moved code by behavior and location, not line number alone.

| Observation at the new revision | Disposition |
|---|---|
| The run failed, selected a different scope, disabled the rule or skipped the target | **Not checked.** State why. |
| The same occurrence remains | **Open.** Avoid posting a duplicate. |
| A comparable run no longer reports it | **Not observed.** Seek independent repair evidence. |
| The original case now behaves correctly under a check that distinguishes the earlier failure | **Verified for that case.** State residual risks and follow-up scope. |

A quiet changed-lines report can omit an unchanged faulty line. Confirm the file **and** active rule. The six constructed cases in [Did the Finding Go Away?](https://arxiv.org/abs/2612.02546v1) illustrate this risk; they do not estimate its production frequency.

## Can the patch weaken its own proof?

Compare old and new test selection, assertions, fixtures, mocks, retries and required jobs. Verify which test runner ran and which cases and comparisons it executed independently of its reported totals. Check whether an expected condition changed by agreement or was simply removed. Look for an equivalent independent regression case when deleting a flagged test. A check that exits successfully after selecting nothing establishes nothing. For code removals, compare a normal call and a supported variation before and after the change. If code is restored, repeat both checks on the full patch.

Match the evidence to the claim:

- **Compatibility:** same input and state, compare outputs, side effects, errors and contracts. Matching an existing defect is parity, not a repair.
- **Resilience:** check representative failures, resource pressure, recovery and rollback, not only a happy path.
- **Speed:** retain the same workload, artifacts and behavior; repeat on unchanged code to estimate noise. Confirm on inputs not used to select the winner.
- **Maintainability:** inspect ownership and duplication, then try a held-back follow-up change. A passing suite cannot establish a clean design.

## Intermittent failure

Track comparable exposures and recurrences of the **same error**, not overall CI color. Separate retries, skipped tests, unrelated errors and missing follow-up. At a known unchanged failure probability of 10% with independent runs, even ten straight passes occur about 35% of the time. This is not a posterior probability of repair. When rates are uncertain or runs correlated, do not claim that confidence.

Specify a follow-up rule and leave insufficient exposure pending. A repeated signature reopens the symptom; recheck the cause before declaring the same defect. See [Atlow et al., section IV-A](https://arxiv.org/abs/2612.14604v1) for one study-specific rule, not a universal threshold.
