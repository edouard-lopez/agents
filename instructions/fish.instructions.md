---
description: 'Conventions for Fish scripts'
applyTo: '**/*.fish'
---

# Fish Scripting Guidelines

Fish is not a POSIX shell. Do not copy `sh` or Bash syntax into Fish files.

## Script Structure

- Write one public function per file, and give the file the name of the function. Fish then autoloads it from `functions/`
- Group all code in functions. Do not leave commands at top level, except in `conf.d/` and test files
- Do not add a shebang unless asked: Fish loads the file, nobody executes it
- Describe each function with `--description`
- Name parameters with `--argument-names`, and parse options with `argparse`
- Declare variables with an explicit scope: `set --local`, `set --global`
- Give each function one task and a name that starts with a verb

## Error Handling & Safety

- Fish has no `set -e`, `set -u` or `pipefail`: a script continues after an error. Check each command that can fail: `command; or return`
- Check `$pipestatus` when an earlier command in a pipeline can fail
- `set name (command)` keeps the status of `command`, so `or return` works on the next line
- Validate required parameters before any other work: `test -n "$name"; or return 1`
- Write error messages to stderr with context, and return a non-zero status
- Quote a variable inside `test`: `test -n "$var"`. Fish does not split variables on spaces, but an empty one disappears
- Use `{$var}` to separate a name from the text after it. `${var}` is an error in Fish
- Do not use `eval`
- Create temporary files with `mktemp`, and remove them on every path out of the function
- Use long options for commands: `string match --quiet`, `rm --force`

## Long Commands

- Split a command over several lines when it has three or more options and arguments in total
- Put one option, with its value, or one argument on each line, and indent these lines by 4 spaces
- End each line except the last with `\`, with no space after it

```fish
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

- Parse JSON with `jq` and YAML with `yq`, never with `grep`, `awk` or `string split`
- Check that they are installed with `command --query jq`, and fail with a clear message
- Put filters in single quotes, and use `jq --exit-status` when a field is required

## Tests & Checks

- Follow the [TDD guidelines](./tdd.instructions.md) for every new or changed function
- Test with [Fishtape](https://github.com/jorgebucaran/fishtape)
- Do not use ShellCheck: it does not support Fish
- Before you finish, run the commands below. If a tool is missing, say so and do not skip it silently

```fish
fish --no-execute functions/git_summary.fish
fish_indent --check functions/git_summary.fish
fishtape tests/*.fish
```

## Example

`functions/git_summary.fish`:

```fish
function git_summary --description 'Display a summary of the git status'
    if not git rev-parse --git-dir >/dev/null 2>&1
        echo 'Error: not a git repository' >&2
        return 1
    end

    set --local branch (git branch --show-current)
    or return
    set --local modified (git diff --name-only)
    or return
    set --local staged (git diff --cached --name-only)
    or return

    test -n "$branch"; or set branch 'detached HEAD'

    echo "Branch: $branch"
    echo "Modified: "(count $modified)
    echo "Staged: "(count $staged)
end
```

`tests/git_summary.fish`:

```fish
source (status dirname)/../functions/git_summary.fish

set --local repository (mktemp --directory)
cd $repository

@test 'fails outside a git repository' (git_summary 2>/dev/null; echo $status) -eq 1

git init --quiet
touch new-file
git add new-file

@test 'counts staged files' (git_summary)[3] = 'Staged: 1'

cd -
rm \
    --recursive \
    --force \
    $repository
```
