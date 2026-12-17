# Measure what the reviewer improves

## Build a fair replay

Sample known defects with pre-merge evidence, accepted substantive comments and reviewed clean controls. Include cross-file changes and difficult counterexamples. A later fix or revert is a lead, not a label. Have a person confirm what could be known before merge and which change introduced the issue. Hide later fixes, historical comments and verdicts from the system under test.

Define a match by root cause, triggering behavior and location. Count each true defect once. Track duplicate comments as noise. Inspect disputed labels and validate automated judges against human decisions before relying on them. Keep a held-out set and show uncertainty and actual counts for small samples.

## Identify the stage

- Missing candidates: test code access, caller coverage, finder design or risk routing.
- Good candidates rejected: inspect verifier counterevidence, uncertainty handling and false negatives.
- Repetition or nit floods: fix grouping, prior-comment matching, ranking and deterministic filters.
- Model pairing: compare the baseline, a fresh reader with the same model and permitted alternatives. Test both directions before assuming a different provider is better.
- Supposed repairs: examine follow-up selection, changed rules and independent verification. Count false closures and unresolved outcomes.

## Keep the denominators visible

| Question | Measure |
|---|---|
| Are the reports right? | Confirmed unique introduced defects among adjudicated reports; show unresolved and duplicates separately. |
| What did review miss? | Labeled discoverable defects caught out of all such defects, including skipped eligible changes. Track later escapes separately. |
| Do people act on comments? | Accepted or acted-on comments among eligible comments. This is not defect precision or repair. |
| How often did a clean review stand? | Clean sign-offs without a later detected issue in a defined window. This is not recall. |
| Was the original problem fixed? | Verified repairs, open cases, pending evidence, false closures and recurrence by finding. |
| What did it cost? | Total cost per true defect, latency, review time, comment burden, eligible changes and actual human involvement. |

Choose the relative cost of misses and noise before tuning. Favor recall where missed harm dominates, precision where noise impairs action. Recheck after changes to prompts, models, effort, access or routing. Vendor acceptance and alignment figures are operational measures, not independent defect labels; see [the Roblox paper](https://arxiv.org/abs/2612.17494v1).
