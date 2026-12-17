# Put each requirement where it can work

| Need | Mechanism | Evidence |
|---|---|---|
| Most tasks need an unusual project fact | Short shared instruction or scoped rule | It is present for the relevant request, including the intended subdirectory. |
| Occasional judgment or a repeatable procedure | A focused skill with a precise description | Relevant requests trigger it and results improve. |
| A long example or a rare decision | A linked reference with a reason to open it | A representative task retrieves the right section without loading the rest. |
| A missing operation | An approved tool or script | Its results and failures are observable on a safe fixture. |
| A non-negotiable property | A required test, CI gate, linter or permission boundary | A controlled violation fails as intended, even without the skill. |

## Design for the caller

Split skills by a distinct reason to invoke them. Split references by the question the reader needs to answer. In the description name the task, common wording and the boundary with nearby skills. Keep the entry useful on its own: decision, default, exceptions, evidence to return and when to stop. Prescribe steps only when order or completeness matters. Use relative links from the skill directory; check them from another working directory.

Example: “Why did our coding agent ignore a local convention?” needs the rule-loading path. “Why did it forget an approved decision after a summary?” needs session recovery. Avoid telling both skills to activate on every agent task.

## Verify the route

Inspect the installed client's discovery diagnostics and collisions. With the full skill set available, try a clear request, a realistic paraphrase, a neighboring task and an unrelated task. Check actual skill and reference reads, outcome quality and unnecessary context. Then explicitly invoke the skill on a failed case: a correct forced result points to discovery or selection, not necessarily poor content.

For high-impact operations, keep the permission check outside the skill. An explicit command may reduce accidental activation but does not confer authority. Review and pin executable integrations and their access separately from Markdown. Use a local tool when it suffices; add a service only for a concrete integration need.
