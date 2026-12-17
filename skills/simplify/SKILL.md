---
name: simplify
description: Simplify a working code change without changing behavior. Use when asked to clean up the current diff or when implementation has left duplicated logic, needless nesting or unused abstractions. Best after focused tests pass and before final verification and independent review. Skip trivial changes and read-only reviews.
license: CC-BY-SA-4.0
metadata:
  author: Lukáš Chmelař
  source: https://github.com/LukasCh/agent-context
---

# Simplify a working change

Consider this optional cleanup after focused checks pass and before final verification and independent review. Name what makes the change hard to follow. If you cannot identify a concrete improvement, leave the change alone. Fewer lines are not the goal.

## Start from a known result

- Inspect the requested change against its agreed baseline, including relevant new files. Read enough surrounding code to understand callers. If you cannot separate the change from unrelated work, ask for scope. Note the current state of the lines you may edit, including uncommitted work.
- Identify the intended behavior. Confirm the focused checks actually exercised the relevant cases and passed on this version. Run them if needed and permitted. If you lack that evidence, permission to edit or the ability to rerun the checks, offer suggestions only.

## Make one pass

- Look for duplicate decisions, needless nesting, speculative options and wrappers that only forward arguments. Prefer an existing local idiom when it has the same semantics. Don't introduce a shared abstraction just because two fragments look alike.
- Preserve observable behavior, including public contracts, errors, side effects and their order. Keep security boundaries and tests intact. Don't weaken checks, change expectations or mix in unrelated fixes. Skip a candidate if equivalence is uncertain.

**Example:** Two new branches end in `return format(result)`. Move the call after the branches if its inputs, timing and error handling stay the same. If one call sits inside a `try` that handles formatting errors, moving it outside could turn a fallback into an exception. Keep both calls.

## Verify and stop

Compare your edits with the state just before cleanup. Rerun the focused checks, confirm the same cases ran against the edited code and exercise the edge case most likely to differ.

If verification fails or becomes unavailable, reverse only your own edits. Never reset, restore or stash the whole file to undo a cleanup. If you cannot safely separate your edits, stop and say so.

Report what became simpler (or why nothing changed), what passed, failed or remains unchecked, and any rollback. Leave the resulting diff for normal final checks and independent review. Do not start another cleanup pass.

[Test-based pruning](https://arxiv.org/abs/2611.34875v1) can remove needed behavior. [Repeated refactoring requests](https://arxiv.org/abs/2610.36346v1) can restart editing after an agent stops. One pass is a practical limit, not a proven optimum.
