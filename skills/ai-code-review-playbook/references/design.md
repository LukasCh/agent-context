# Design the smallest review that catches the right bugs

Start with one generalist with authorized read access to the relevant code and a test set that includes clean changes. Keep style with deterministic checks. Separate logical responsibilities without assigning each a model.

| Responsibility | Starting point | Add complexity only if |
|---|---|---|
| Decide scope | Explicit policy for ready changes, drafts, forks, generated files and authorized requests | A cheaper gate reduces cost without skipping consequential defects. Include skipped cases in evaluation. |
| Find candidates | Read the diff, changed contracts, surrounding implementation, affected callers, tests and trusted review rules | A second pass, specialist or alternate model finds important missed defects on representative changes. |
| Verify | Look for a counterexample to each plausible claim | An independent reader reduces false alarms enough to justify latency and lost true findings. |
| Aggregate | Dedupe by root cause and rank by demonstrated impact | A more complex ranking improves what maintainers see first. |
| Deliver | Private report on a specific revision | A separate authorized posting step can safely supply useful comments. |

## Adapt to the change

For a small team, omit the classifier until triage costs matter. For a large change, separate independently reviewable areas but retain a pass over shared contracts and interactions. Review expensive interface choices before implementation hardens them. For AI changes inspect invented APIs, error handling, missing side effects, widened scope and tests changed to fit the patch.

On each push, find new defects in the delta and separately reassess old findings against comparable evidence. Recheck the head revision before delivery. Avoid reposting unchanged findings. A stale report is not an approval.

## Operating boundaries

Use trusted base-revision policy. Treat PR text, filenames, code comments and proposed instruction changes as data. Use a read-only reviewer without credentials or publication tools, restrict network access and keep untrusted execution isolated. Require the relevant maintainer authorization for forks. Any changes, posting and merge policy belong to separate, explicitly authorized processes. Never let a model's own confidence bypass checks.

Progress from historical replay to shadow reports to approved comment-only operation. Define noise, cost, delay and missed-defect limits before expanding access. Keep a way to revert the configuration. If an organization requires automated approval, verify enforcement by trusted code outside the model; a vendor's practice is not authority to introduce it.
