# Define what it means to resume

A conversation can survive while the checkout, goal owner or worker changes. Specify which state each recovery path restores and what the first action must verify. These are examples from particular releases and designs, not assumptions about another client.

| Boundary | What the policy must distinguish |
|---|---|
| A paused model turn | A stop reason alone need not permit continuation. In Anthropic's [December 2026 Resumable Messages beta](https://platform.claude.com/docs/en/release-notes/overview), check [token availability](https://platform.claude.com/docs/en/build-with-claude/resumption-responses). [Compaction requests get no token](https://platform.claude.com/docs/en/build-with-claude/resumption-requests). Its [client tool protocol](https://platform.claude.com/docs/en/build-with-claude/resumption-special-cases) defers calls during a pause, rejects execution of incomplete calls and requires accounting for non-skipped calls across the turn at a final tool-use stop. |
| A restored conversation or a fork | Identify which session owns the goal, remaining budget, current permissions and held input. [Claude Code 2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349) kept the goal with the still-open original. [Codex 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0) describes holding prompts when a permission change cannot be confirmed after reconnecting. |
| A replaced workspace | Check the root, revision, pending diff and ownership. [Shopify's River](https://shopify.engineering/under-the-river) separates durable session identity from a disposable sandbox. |
| An interrupted wait | Distinguish the caller’s wait, the worker’s deadline and the enclosing workflow’s lifetime. In [Pi Subagents 0.91.0](https://github.com/nicobailon/pi-subagents/blob/v0.91.0/docs/tool-reference.md), an elapsed wait can leave work running. Check the original run ID before considering another launch. |
| A message between agents | A [recorded answer](https://github.com/tobi/bb-project-bots/blob/f5558c18e6bb3c129aa74debb2e6b1a6a5beaf23/lib/inbox-server.ts#L424-L466) is not proof of receipt or action. Check the intended recipient, pending messages and observed effects. |

## Specify the first decision

Compare the recovered goal, chosen plan, reason and next action with the latest authorized instructions and actual effects. A summary grants no authority. A later correction can justify changing direction. If the task is complete, a generic continuation request must not restart it.

**Restoring a result, resuming a run and retrying a job are different.** OpenClaw's [stable restart guide](https://raw.githubusercontent.com/openclaw/openclaw/v2026.12.16/docs/automation/cron-jobs/how-it-works.md) describes restoring a matching terminal result without replay and a fresh attempt for eligible interrupted jobs. The [2026.12.16 changelog](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.16.md) adds a guard the guide omits: reported possible changes stop automatic retries. In the [2026.12.18 beta](https://raw.githubusercontent.com/openclaw/openclaw/v2026.12.18-beta.2/docs/automation/cron-jobs/how-it-works.md), an eligible detached run can instead resume once after a graceful restart with the same receipt, session and remaining timeout. Do not assume the beta path exists in stable.

**Test case: a write timed out.** [Prakash's example](https://martinfowler.com/articles/durable-execution-agents.html) shows how a lost reply can lead to a duplicate order. Design the policy around the recipient's record, not just the caller's log:

- **Queued or active:** preserve the existing run and its owner.
- **Completed:** verify the outcome instead of submitting another write.
- **Failed before execution:** check current intent and authority before any retry.
- **Unknown:** stop before another write or a substitute action. Identify the missing evidence and who can resolve it.

Include two separately authorized requests with identical parameters. [AWS's request identity design](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) distinguishes caller intent from payload equality. Test for lost intended effects as well as duplicates.
