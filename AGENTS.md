
Check the instructions for your shell below. Each section provides guidance specific to the shell context you might need to use.

## Installation

Install in user config directory:

```
git clone git@github.com:edouard-lopez/agents.git $XDG_CONFIG_HOME/agents
```

Update global `CLAUDE.md` to reference the file:

```
mkdir -p ~/.claude
grep -qsF '@~/.config/agents/AGENTS.md' ~/.claude/CLAUDE.md \
  || printf '\n@~/.config/agents/AGENTS.md\n' >> ~/.claude/CLAUDE.md
```

## Github guidelines

I'm [edouard-lopez](https://github.com/edouard-lopez/), I own and maintain the following organization:

* [parlr](https://github.com/parlr/) ;
* [pure-fish](https://github.com/pure-fish/) ;

refer to [./instructions/github.instructions.md](./instructions/github.instructions.md)

## Coding guidelines

* Work with clean code principles in mind
* Use Test-driven development (TDD): refer to [./instructions/tdd.instructions.md](./instructions/tdd.instructions.md)

## Refactoring guidelines

* This extends [Coding guidelines](#coding-guidelines)
* Ensure that refactoring does not break existing functionality

## Shell scripts guidelines

* This extends [Coding guidelines](#coding-guidelines)
* The shebang decides which instructions apply, not the extension
* Apply the [TDD guidelines](./instructions/tdd.instructions.md) to every new or changed `sh`, Bash and Fish script

### sh guidelines

`sh` means BusyBox-compatible, as in the Alpine Docker image. Refer to [./instructions/sh.instructions.md](./instructions/sh.instructions.md)

### Bash guidelines

refer to [./instructions/bash.instructions.md](./instructions/bash.instructions.md)

### Fish guidelines

refer to [./instructions/fish.instructions.md](./instructions/fish.instructions.md)

## Git guidelines

refer to [./instructions/git.instructions.md](./instructions/git.instructions.md)
