---
description: 'Conventions for sh scripts that run on BusyBox and dash'
applyTo: '**/*.sh'
---

# sh Scripting Guidelines

Here, `sh` means the shell of the Alpine Docker image: BusyBox `sh`. Scripts must also run on dash, the `/bin/sh` of Debian and Ubuntu.

## Scope

- The shebang decides which rules apply, not the extension
- Follow this file for `#!/bin/sh`, `#!/usr/bin/env sh`, or a file without a shebang
- Follow [bash.instructions.md](./bash.instructions.md) when the shebang names `bash`, even if the file ends in `.sh`

## Script Structure

- Start with `#!/bin/sh`, then a comment that states the purpose of the script
- Group all code in functions. Only the shebang, comments, `set`, `readonly` constants, function definitions and the final `main "$@"` stay at top level
- End the file with `main "$@"`
- Give each function one task and a name that starts with a verb
- Copy positional parameters into named `local` variables at the top of the function
- Declare `local` variables first, then assign them on another line. `local` is not in POSIX, but BusyBox and dash both support it

## Portability

Do not use these Bash features:

| Avoid | Use |
| ----- | --- |
| `[[ a == b ]]` | `[ a = b ]` |
| arrays | `set -- a b c`, then `"$@"` |
| `(( i++ ))` | `i=$((i + 1))` |
| `function name {` | `name() {` |
| `source file` | `. ./file` |
| `<(command)`, `<<< "text"` | a pipe, a here-document or a temporary file |
| `${var//a/b}`, `${var:0:3}` | `sed`, `cut`, `${var#prefix}`, `${var%suffix}` |
| `&> file` | `> file 2>&1` |
| `echo -e`, `echo -n` | `printf` |

- Use short options for standard utilities: `grep -q`, `rm -f`, `wc -l`. BusyBox rejects many long ones
- Use long options for other tools, such as `git` and `jq`

## Error Handling & Safety

- Start with `set -eu`. Do not use `set -o pipefail`, because some dash versions reject it
- A pipeline returns only the status of its last command. When an earlier command can fail, save its output in a variable first, then process it
- `set -e` has no effect inside a function called from `if`, `&&`, `||` or `!`. Inside such a function, check each command: `command || return 1`
- Validate required parameters before any other work
- Write error messages to stderr with context, and return a non-zero status
- Quote every expansion: `"$var"`, `"$(command)"`, `"$@"`
- Do not use `eval`
- Create temporary files with `mktemp` and remove them with `trap cleanup EXIT`. Add `trap 'exit 130' INT` and `trap 'exit 143' TERM`, because dash and BusyBox skip the `EXIT` trap when a signal kills them

## Long Commands

- Split a command over several lines when it has three or more options and arguments in total
- Put one option, with its value, or one argument on each line, and indent these lines by 4 spaces
- End each line except the last with `\`, with no space after it
- Write short options separately, one per line: `-r` and `-n`, not `-rn`

```sh
grep \
    -r \
    -n \
    -e "$pattern" \
    "$directory"
```

## Output & Comments

- Print only what the user needs
- Write comments that explain why, not what

## JSON and YAML

- Parse JSON with `jq` and YAML with `yq`, never with `grep`, `sed` or `awk`
- The Alpine image does not include them: check with `command -v jq` and fail with a clear message
- Put filters in single quotes, and use `jq --exit-status` when a field is required

## Tests & Checks

- Follow the [TDD guidelines](./tdd.instructions.md) for every new or changed script
- Test with [Bats](https://github.com/bats-core/bats-core). Run the whole script with `busybox sh`, then check its output and exit status
- Do not load `sh` functions into a Bats test: Bats runs on Bash, which hides BusyBox errors
- Before you finish, run the commands below. If a tool is missing, say so and do not skip it silently

```sh
shellcheck --shell=dash script.sh
shfmt \
    --language-dialect posix \
    --indent 4 \
    --diff \
    script.sh
bats tests/
```

## Example

`git-summary.sh`:

```sh
#!/bin/sh
# Display a summary of the git status.
set -eu

fail() {
    printf 'Error: %s\n' "$1" >&2
    exit 1
}

count_lines() {
    local text
    text="$1"

    if [ -z "$text" ]; then
        echo 0
        return
    fi
    printf '%s\n' "$text" | wc -l
}

print_summary() {
    local branch modified staged
    branch="$(git branch --show-current)"
    modified="$(git diff --name-only)"
    staged="$(git diff --cached --name-only)"

    printf 'Branch: %s\n' "${branch:-detached HEAD}"
    printf 'Modified: %s\n' "$(count_lines "$modified")"
    printf 'Staged: %s\n' "$(count_lines "$staged")"
}

main() {
    git rev-parse --git-dir >/dev/null 2>&1 || fail 'not a git repository'
    print_summary
}

main "$@"
```

`tests/git-summary.bats`:

```bash
#!/usr/bin/env bats

setup() {
    script="$BATS_TEST_DIRNAME/../git-summary.sh"
    cd "$BATS_TEST_TMPDIR"
}

@test "fails outside a git repository" {
    run busybox sh "$script"
    [ "$status" -eq 1 ]
    [ "$output" = "Error: not a git repository" ]
}

@test "counts staged files" {
    git init --quiet --initial-branch=main
    touch new-file
    git add new-file

    run busybox sh "$script"
    [ "$status" -eq 0 ]
    [ "${lines[0]}" = "Branch: main" ]
    [ "${lines[2]}" = "Staged: 1" ]
}
```
