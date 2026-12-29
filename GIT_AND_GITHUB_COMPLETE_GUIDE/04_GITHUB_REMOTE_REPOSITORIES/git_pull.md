# git pull
## What it does
Fetch remote changes and integrate them into the current branch.

## Syntax and example
```bash
git pull origin main
```

## Explanation and usage
Normally performs fetch followed by merge; configuration or `--rebase` can make integration use rebase. Ensure local work is committed or safely stashed first. It is not the same as fetch.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git pull helps us fetch remote changes and integrate them into the current branch.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
