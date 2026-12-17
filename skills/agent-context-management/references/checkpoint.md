# Preserve decisions and evidence

A checkpoint records work that can be verified. A summary reduces what must be carried in the next request. You may need the first without the second.

Use the project's approved record if one exists. If writing is outside scope, return the handoff in the conversation. Keep secrets and unrelated private data out; point to authorized artifacts rather than reproducing sensitive output.

```text
Goal / success check:
Scope, prohibitions, approvals and owner:
Current plan and why; rejected alternative and reason:
Repository, revision, worktree and uncommitted changes:
Verified: check, actual selection, result and evidence locator:
Failed / untested / uncertain:
Live processes, pending calls, messages and decisions:
Next authorized action; stop if:
```

- **Keep exact:** recent corrections, unresolved user questions, essential identifiers, error text and test selection. When too large, mark omissions and give a precise retrieval cue. Never truncate the newest constraint silently.
- **Condense:** previous attempts and why a plan changed. Preserve uncertainty: “probably flaky” is not “confirmed flaky.”
- **Point to:** large logs, media, diffs and source documents. State which part to recover for which decision. Verify the locator works in the receiving context.

Example: “The package test command exited zero but selected no tests. The export path changed; check the test filter before calling this fixed. A staging run needs separate approval.” This is more useful than “tests passed; deploy next.”

For a summarizer implementation, build the candidate separately, reconcile events arriving during generation in order, validate the result and switch atomically. Preserve recoverable history on failure. Test a new instruction arriving during compaction, a late tool result, and a final message larger than the normal tail allowance.
