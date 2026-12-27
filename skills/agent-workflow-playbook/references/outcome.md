# Define the result before the process

For a small reversible fix, reproduce the reported failure and identify the expected behavior. If plausible interpretations lead to different observable results, clarify the difference with the owner before writing acceptance tests. Check the agreed behavior in the implementation. For costly changes, settle the interface, state ownership, failure behavior and migration order before dividing the work. Check a ticket's proposed fix against the code; a correct symptom can have a wrong diagnosis.

## A compact brief

```text
Goal / beneficiary:
Current behavior and reproducible input:
Expected result and independent basis:
Done when: named check, expected selection, expected observation
Invariants: compatibility, data, performance, permissions, exclusions
Existing authority: allowed tools, paths, actions, resources
Stop when: decision owner, irreversible change, missing evidence, hard limit
Parallel work would help if:
Handoff: change, evidence, uncertainty, next owner
```

Leave sequencing open except where dependencies or approvals require an order. Say **why** an invariant matters. For a replacement, compare the same request and state against a known implementation, including side effects such as cache writes. Distinguish intended changes and existing defects from parity. A mock proves its own boundary, not the live integration.

## Automating a repeatable handoff

Walk a representative ticket through the current process. Identify where people make product decisions, grant authority, inspect evidence or supply missing context. Automate a bounded, observable segment first. For each transition record the input revision, success check, owner, stop condition and what a retry would repeat. A stage need not correspond to a separate agent.

Example: preserve old client behavior while replacing a server. A failing contract-test runner might allow another approved check against the same clients **if the requirement is compatibility and the runner is not mandatory**. Lint is not equivalent. Dropping support, bypassing a required gate or changing production needs separate authority.

A trigger starts work, not permission. Keep the approved scope and review decision attached to the exact revision. Record partial outcomes; don't promote a passing stage into a claim that the whole workflow shipped.
