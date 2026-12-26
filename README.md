# agent-context

Seven [Agent Skills](https://agentskills.io/specification) for setting up coding agents, auditing how tools interact, choosing a workflow, designing context policies, simplifying changes, evaluating AI code reviews and learning from past work. Use them with Claude Code, Codex, Pi or another client that supports the Agent Skills format.

Each skill is a self-contained Markdown playbook with practical checks and examples. Some include references to supporting research. No plugin, executable extension or runtime dependency is required.

## Choose a skill

| If you're asking… | Start here |
| --- | --- |
| What does an agent need to work in this repository? | [Repository setup](skills/agentic-development-setup-playbook/SKILL.md) |
| How do my AI tools, extensions and repository rules work together? | [Setup audit](skills/setup-audit/SKILL.md) |
| Should I change the workflow, delegate a task, or try a different model? | [Workflow design](skills/agent-workflow-playbook/SKILL.md) |
| How should our agent preserve decisions across compaction without repeating completed work? | [Agent context management playbook](skills/agent-context-management-playbook/SKILL.md) |
| Can I make this working change easier to follow before review? | [Simplify](skills/simplify/SKILL.md) |
| How do I know whether an AI reviewer catches real defects? | [Code review](skills/ai-code-review-playbook/SKILL.md) |
| What worked, what caused rework, and what should we try next time? | [Retrospective](skills/retrospect/SKILL.md) |

## Install

Choose one installation method. If the repository is private, make sure Git can clone it with your GitHub account.

### Claude Code, Codex and other supported clients

Use the [Skills CLI](https://github.com/vercel-labs/skills) to see what's available, then choose skills and clients interactively:

```sh
npx skills add LukasCh/agent-context --list
npx skills add LukasCh/agent-context
```

To install just the code review playbook, run the line for your client. The `-g` flag installs it for your user account. Omit it for the current project:

```sh
npx skills add LukasCh/agent-context --skill ai-code-review-playbook -a claude-code -g
npx skills add LukasCh/agent-context --skill ai-code-review-playbook -a codex -g
```

### Pi

Install all seven skills with [Pi](https://pi.dev)'s built-in package manager:

```sh
pi install git:github.com/LukasCh/agent-context
```

For SSH access, use `pi install git:git@github.com:LukasCh/agent-context` instead. Run `/reload` in an existing Pi session.

### Manual installation

Copy a **whole skill directory** from [skills/](skills/), including its `references/` folder if present, into one of the locations below. For example, a personal Claude Code install should put the entry file at `~/.claude/skills/ai-code-review-playbook/SKILL.md`.

| Client | Personal | Project |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| Pi | `~/.pi/agent/skills/` | `.pi/skills/` |

Pi also reads the `.agents/skills/` locations. If you already share skills with Codex there, don't install a second copy in Pi.

## Try it

A client can select a skill from its description. To ask for one explicitly, enter the example for your client **in the agent prompt**, not the shell:

| Client | Example |
| --- | --- |
| Claude Code | `/ai-code-review-playbook The finding disappeared. How do we verify the fix?` |
| Codex | `$ai-code-review-playbook Did the second review cover the same code?` |
| Pi | `/skill:ai-code-review-playbook Could a weaker test have hidden the failure?` |

The [repair guide](skills/ai-code-review-playbook/references/repair.md) explains how to check whether the reviewer still examined the affected code and whether the original failure can be reproduced. Skills provide guidance; they don't grant permissions or enforce checks.

### Agent context management playbook

Try `/skill:agent-context-management-playbook How should our agent handle a tool result that arrives during compaction?` in Pi. The [playbook](skills/agent-context-management-playbook/SKILL.md) helps design and test a policy. It isn't for routine requests to compact, write a handoff or resume work.

### Simplify a working diff

An agent can select [simplify](skills/simplify/SKILL.md) when a working change has unnecessary complexity. The best time is after focused tests pass and before final checks and independent review. The skill fits in one file, makes one pass and leaves an already clear diff alone.

To request it directly, try `/skill:simplify Focus on the new parser branches.` in Pi or `$simplify Focus on the new parser branches.` in Codex. If your client already has a command named `/simplify`, check which one it runs.

### Audit a setup or review past work

- `/skill:setup-audit` lists the ways work gets done in the repository and asks which to audit. The last option, Everything, also checks guidance files that none of them uses. The audit includes plugins and shared pipelines the repository loads, and asks before reading any other repository. Choose a path and whether to include session evidence. `/skill:setup-audit Everything, static only` predicts behavior without opening history. `/skill:setup-audit Audit testing against the last five sessions in this project` uses [retrospect](skills/retrospect/SKILL.md) to compare configuration and observed behavior in one report. Everything alone never grants history access. In Claude Code and Pi, this skill runs only when you ask for it.
- `/skill:retrospect Review this session.` This stays in the conversation and the subagents it started. To request a bounded local history search instead, try `/skill:retrospect Review the last five sessions in this project for repeated test runs.`

Both skills are read-only guidance. Use only material authorized for the model. If the client can't isolate relevant evidence safely, provide redacted excerpts instead.

## Keeping skills portable

For a new playbook, use `skills/<name>/SKILL.md`. Match the frontmatter `name` to the directory and explain when to use the skill in `description`. Link to supporting files with relative paths. Keep client-specific commands in this README so the same playbook works across agents.

## License and attribution

Copyright © 2026 Lukáš Chmelař (LukasCh). The original text in this repository is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) ([legal text](LICENSE)). Linked third-party material is not covered by this license.

When sharing a copy or adaptation, credit the author, link to the license, indicate changes and keep any previous change notices. Share adaptations under the same or a compatible license. Suggested credit:

> Based on [agent-context](https://github.com/LukasCh/agent-context) by Lukáš Chmelař, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
