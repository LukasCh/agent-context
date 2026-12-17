# agent-context

Four Markdown skills for [Pi](https://pi.dev) about setting up coding agents, deciding how to use them, and checking their work. Each skill starts with a short decision guide and links to examples and checks for specific situations.

| If you're asking… | Start here |
| --- | --- |
| What does an agent need to work in this repository? | [Repository setup](skills/agentic-development-setup-playbook/SKILL.md) |
| Should I change the workflow, delegate a task, or try a different model? | [Workflow design](skills/agent-workflow-playbook/SKILL.md) |
| How can I resume a long session without losing important decisions? | [Context management](skills/agent-context-management/SKILL.md) |
| How do I know whether an AI reviewer catches real defects? | [Code review](skills/ai-code-review-playbook/SKILL.md) |

## Use with Pi

```sh
pi install git:github.com/LukasCh/agent-context
```

Run `/reload` in an existing session. Pi can select a skill by its description, or you can invoke one directly. For example:

```text
/skill:ai-code-review-playbook How can we tell a fixed finding from one the reviewer missed on the second pass?
```

The skills are guidance, not executable extensions. They don't grant permissions or replace checks enforced by your tools.

## License and attribution

Copyright © 2026 Lukáš Chmelař (LukasCh). The original text in this repository is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) ([legal text](LICENSE)). Linked third-party material is not covered by this license.

When sharing a copy or adaptation, credit the author, link to the license, indicate changes and keep any previous change notices. Share adaptations under the same or a compatible license. Suggested credit:

> Based on [agent-context](https://github.com/LukasCh/agent-context) by Lukáš Chmelař, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
