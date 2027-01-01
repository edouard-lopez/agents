# agents

> Agents instructions and [skills] to guide coding agents based on [agents.md format][agents].

## Instructions

| Instruction | Description |
| ------------- | ------------- |
| [Top-level guidelines](./AGENTS.md) | High-level coding and refactoring guidelines for agents. References instruction to use. |
| [Copilot instructions](./instructions/copilot-instructions.md) | Review actionable, high-confidence issues, prioritizing security, correctness, and project-specific concerns. |
| [TDD instructions](./instructions/tdd.instructions.md) | Write a failing test first, in any language, and cover existing code before changing it. |
| [sh instructions](./instructions/sh.instructions.md) | Write portable `sh` scripts that run on BusyBox (Alpine) and dash, tested with Bats. |
| [Bash instructions](./instructions/bash.instructions.md) | Write Bash 5 scripts with functions, strict error handling and Bats tests. |
| [Fish shell instructions](./instructions/fish.instructions.md) | Write autoloaded Fish functions with explicit error handling and Fishtape tests. |

[agents]: https://github.com/agentsmd/agents.md
[skills]: https://agentskills.io/
