# git status
## What it does
Show the current branch and staged, unstaged and untracked changes.

## Syntax and example
```bash
git status --short
```

## Explanation and usage
Use frequently before and after operations. `--short` gives compact status. It does not change files.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git status helps us show the current branch and staged, unstaged and untracked changes.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
