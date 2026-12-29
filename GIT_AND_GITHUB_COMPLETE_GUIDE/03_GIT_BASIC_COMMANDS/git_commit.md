# git commit
## What it does
Save the staged snapshot in local repository history.

## Syntax and example
```bash
git commit -m "Add initial documentation"
```

## Explanation and usage
A commit normally requires staged changes and configured author identity. Use clear imperative messages. `git commit -am "..."` stages modifications/deletions to already tracked files, but does not include new untracked files.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git commit helps us save the staged snapshot in local repository history.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
