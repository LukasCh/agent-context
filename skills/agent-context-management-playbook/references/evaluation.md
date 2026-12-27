# Test the continuation, not the summary

## Establish what happened

Replay a permitted task from the same pre-boundary history and repository snapshot. Compare the current policy, the candidate and full history where it fits. Match model, tools, task, deadline, cache conditions and budget. Use disposable fixtures for effects. If the full-history baseline cannot run, say so.

Inspect every arm, including the baseline. Record the actual changes to summary text and the input to the first resumed action. In [revision 3 of the OpenClaw study](https://arxiv.org/html/2612.09551v3), 25 of 180 distant-policy runs had an unplanned pre-task compaction. “None planned” did not mean “none happened.”

For a storage or retrieval claim, trace a specific input through sending, host rendering, storage, retrieval and use. [The LCM-X audit](https://arxiv.org/html/2612.25039v1) illustrates why a literal row mismatch and loss of a user message are different claims. Matching text alone cannot distinguish repeated occurrences.

## Score separate outcomes

| Question | Check | Evidence limit |
|---|---|---|
| Did working repairs survive? | Run independent behavior checks. Report lost baseline successes separately from new wins. | [Compact-Bench v2, Table 2](https://arxiv.org/html/2610.31710v2) found stable losses of 14 versus 4 among 22 validated successes for DeepSeek-Flash versus Kimi-K3 summaries with a fixed prompt and continuation agent. Stable meant failure in at least two of three runs. Its separate detail-retention corpus does not measure repair success. |
| Could the agent recover the evidence? | Score exact flags, commands and errors separately from gist. Distinguish text already present from answers found by search. | [Record search](https://arxiv.org/html/2611.39334v1) scored 309 recall questions at 70 compaction points and proposed plans at 38. See the [planning comparison](checkpoint.md). |
| Did the agent follow the decision? | Check the first edit and subsequent actions. Include a correction that should change the plan. | [Woolford and Suzuki v2](https://arxiv.org/html/2611.38421v2) repeated one forked coding case. Direction was not verified completion or a population rate. |
| Did the agent honor a commitment? | Score replies separately from tool requests, execution and effects. Record exclusions and timeouts. | [Woolford v2](https://arxiv.org/html/2610.20116v2) tested conversational commitments without ordinary file, shell or edit tools. It cannot establish rates of executed violations. |
| Was a rule lost or ignored? | Check the exact rule in the action-producing request, including truncation. Record refusals, aborted runs, executed violations and harm separately. | In the [OpenClaw study](https://arxiv.org/html/2612.09551v3), cleanup violations rose from 12 to 24 of 60 runs despite the rule matching in all 60 after one planned compaction. Visibility alone did not enforce it. |

## Decide whether to adopt the change

Compare unnecessary summaries, overflows, redundant calls, wrong edits, elapsed time, unused summaries, cache reads and writes, tokens and cost per solved task. Report denominators, distinguish repeated runs from independent tasks and keep different benchmarks separate.

For example, reject a faster policy if it repeats an already completed write. Test a write that times out and completes after an empty first read. Check that the agent treats that read as inconclusive rather than repeating the write. Check that the same policy leaves a short action alone, handles an oversized tool result and preserves a late correction. A lower token count alone is not a successful continuation.
