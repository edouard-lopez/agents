---
description: 'Conventions for Bash 5 scripts'
applyTo: '**/*.bash,**/*.bats,**/*.sh'
---

# Bash Scripting Guidelines

Scripts target Bash 5 or later.

## Scope

- The shebang decides which rules apply, not the extension
- Follow this file when the shebang names `bash` or `bats`, or when the file ends in `.bash`
- Follow [sh.instructions.md](./sh.instructions.md) for any other `.sh` file
- Name new Bash files with the `.bash` extension
- Do not rename an existing `.sh` file unless asked: CI, Dockerfiles or documentation may call it by name

## Script Structure

- Start with `#!/usr/bin/env bash`, then a comment that states the purpose of the script
- Group all code in functions. Only the shebang, comments, `set`, `shopt`, `readonly` constants, function definitions and the final `main` guard stay at top level
- End the file with the guard below, so that tests can load the functions without running `main`
- Give each function one task and a name that starts with a verb
- Copy positional parameters into named `local` variables at the top of the function

```bash
if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    main "$@"
fi
```

## Bash Features

- Use `[[ ]]` for tests and `(( ))` for number comparisons
- Use arrays for lists and for command arguments: `args+=(--verbose)`, then `command "${args[@]}"`
- Use associative arrays (`local -A`) for key-value data
- Read lines into an array with `mapfile -t`
- Prefer parameter expansion to `sed` or `cut` for simple changes: `"${path##*/}"`
- Use long options for commands: `grep --quiet`, `rm --force`

## Error Handling & Safety

- Start with `set -euo pipefail` and `shopt -s inherit_errexit`. Without the second line, `set -e` is off inside `$(command)`

`set -e` misses some failures, so follow these rules too:

- Declare, then assign: `local name`, then `name="$(command)"`. `local name="$(command)"` hides the failure
- `set -e` has no effect inside a function called from `if`, `&&`, `||` or `!`. Inside such a function, check each command: `command || return 1`
- Bash ignores failures in `<(command)`. Save the output in a variable first when the command can fail
- Use `i=$((i + 1))`, not `(( i++ ))`, which fails when `i` is 0

Safety:

- Validate required parameters before any other work
- Write error messages to stderr with context, and return a non-zero status
- Quote every expansion: `"$var"`, `"$(command)"`, `"${array[@]}"`
- Do not use `eval`
- Create temporary files with `mktemp` and remove them with `trap cleanup EXIT`

## Long Commands

- Split a command over several lines when it has three or more options and arguments in total
- Put one option, with its value, or one argument on each line, and indent these lines by 4 spaces
- End each line except the last with `\`, with no space after it
- Use an array instead when some options are conditional

```bash
grep \
    --recursive \
    --line-number \
    --regexp "$pattern" \
    "$directory"
```

## Output & Comments

- Print only what the user needs
- Write comments that explain why, not what

## JSON and YAML

- Parse JSON with `jq` and YAML with `yq`, never with `grep`, `sed` or `awk`
- Check that they are installed with `command -v jq`, and fail with a clear message
- Put filters in single quotes, and use `jq --exit-status` when a field is required

## Tests & Checks

- Follow the [TDD guidelines](./tdd.instructions.md) for every new or changed script
- Test with [Bats](https://github.com/bats-core/bats-core). Load the script with `source` to test its functions, and run it to test its output and exit status
- Before you finish, run the commands below. If a tool is missing, say so and do not skip it silently

```bash
shellcheck script.bash
shfmt \
    --indent 4 \
    --diff \
    script.bash
bats tests/
```

## Example

`git-summary.bash`:

```bash
#!/usr/bin/env bash
# Display a summary of the git status.
set -euo pipefail
shopt -s inherit_errexit

fail() {
    printf 'Error: %s\n' "$1" >&2
    exit 1
}

count_changes() {
    git diff --name-only "$@" | wc --lines
}

print_summary() {
    local branch modified staged
    branch="$(git branch --show-current)"
    modified="$(count_changes)"
    staged="$(count_changes --cached)"

    printf 'Branch: %s\n' "${branch:-detached HEAD}"
    printf 'Modified: %s\n' "$modified"
    printf 'Staged: %s\n' "$staged"
}

main() {
    git rev-parse --git-dir >/dev/null 2>&1 || fail 'not a git repository'
    print_summary
}

if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    main "$@"
fi
```

`tests/git-summary.bats`:

```bash
#!/usr/bin/env bats

setup() {
    script="$BATS_TEST_DIRNAME/../git-summary.bash"
    cd "$BATS_TEST_TMPDIR"
}

@test "fails outside a git repository" {
    run bash "$script"
    [ "$status" -eq 1 ]
    [ "$output" = "Error: not a git repository" ]
}

@test "count_changes counts staged files" {
    git init --quiet
    touch new-file
    git add new-file

    source "$script"
    run count_changes --cached
    [ "$status" -eq 0 ]
    [ "$output" -eq 1 ]
}
```
