# agent-context

Four [Agent Skills](https://agentskills.io/specification) for setting up coding agents, choosing a workflow, resuming long sessions and evaluating AI code reviews. Use them with Claude Code, Codex, Pi or another client that supports the Agent Skills format.

Each skill is a self-contained Markdown playbook. It starts with a decision guide and links to checks, examples and supporting research. No plugin, executable extension or runtime dependency is required.

## Choose a skill

| If you're asking… | Start here |
| --- | --- |
| What does an agent need to work in this repository? | [Repository setup](skills/agentic-development-setup-playbook/SKILL.md) |
| Should I change the workflow, delegate a task, or try a different model? | [Workflow design](skills/agent-workflow-playbook/SKILL.md) |
| How can I resume a long session without losing important decisions? | [Context management](skills/agent-context-management/SKILL.md) |
| How do I know whether an AI reviewer catches real defects? | [Code review](skills/ai-code-review-playbook/SKILL.md) |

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

Install all four skills with [Pi](https://pi.dev)'s built-in package manager:

```sh
pi install git:github.com/LukasCh/agent-context
```

For SSH access, use `pi install git:git@github.com:LukasCh/agent-context` instead. Run `/reload` in an existing Pi session.

### Manual installation

Copy a **whole skill directory** from [skills/](skills/), including its `references/` folder, into one of the locations below. For example, a personal Claude Code install should put the entry file at `~/.claude/skills/ai-code-review-playbook/SKILL.md`.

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

## Keeping skills portable

For a new playbook, use `skills/<name>/SKILL.md`. Match the frontmatter `name` to the directory and explain when to use the skill in `description`. Link to supporting files with relative paths. Keep client-specific commands in this README so the same playbook works across agents.

## License and attribution

Copyright © 2026 Lukáš Chmelař (LukasCh). The original text in this repository is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) ([legal text](LICENSE)). Linked third-party material is not covered by this license.

When sharing a copy or adaptation, credit the author, link to the license, indicate changes and keep any previous change notices. Share adaptations under the same or a compatible license. Suggested credit:

> Based on [agent-context](https://github.com/LukasCh/agent-context) by Lukáš Chmelař, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
