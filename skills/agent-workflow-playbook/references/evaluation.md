# Evaluate a workflow or model change

Record the decision and what would make you reject it **before** examining results. Choose representative tasks with known checks, clean controls and meaningful failures. A small smoke set can catch regressions but cannot establish a general win.

## Design a fair comparison

- Freeze the task state, allowed evidence, tools, model identity, effort, provider, limits, instructions, skill versions and checks. Reproduce the baseline. Remove future answers, later fixes and cached conclusions from replays.
- Vary one factor where possible. Separate mandatory API migration from prompt changes. If two versions cannot use the same settings, name both configurations and attribute results accordingly. Confirm which model actually answered.
- Include a paired obstacle: a permitted alternative should succeed in one case; the otherwise identical restricted case should stop. Report needless stops and unauthorized persistence separately.
- For a skill, test matching, adjacent and unrelated requests without naming it. Record whether it was chosen, which references were opened and whether the answer improved. Force the skill in a separate run to distinguish selection from bad advice.
- Repeat unstable cases. Track each win, regression and invalid run, including truncation, timeouts and unselected tests. A broken runner is not a model failure. A larger allowance is a separate comparison within authorized limits.

## Limit tuning bias

Measure normal variation on unchanged code. Preserve inputs, artifacts, tests, side effects and required workloads; a faster build that omits an output isn't a win. Bound attempts and cost. Keep candidate revisions and reasons for rejection. Confirm the selected change on fresh cases not used to select it. Sample-based grades and self-reports are leads to inspect, not independent evidence.

## Decide on delivery, not just benchmark scores

Compare correctness, constraint compliance, elapsed time, review burden, rework and cost across **all** attempts per accepted result. If no task qualifies, show the spend and zero completions rather than computing a ratio. Label unavailable cost data. Reveal a held-back follow-up requirement to expose design debt; rerun the original acceptance checks too.

Report the baseline, candidate, conditions, changed cases, uncertainty, adoption decision and rollback signal. For linked tasks, record the state and feedback each step inherited. Report the share of steps passed separately from the share of assignments that passed every required step. Retest after model, tool, permission or instruction changes. Remove an obsolete workaround only if the protected cases still pass. Keep a named owner and refresh examples that have become training material for the team.
