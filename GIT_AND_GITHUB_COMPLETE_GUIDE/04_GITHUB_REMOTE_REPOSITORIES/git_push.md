# git push
## What it does
Send local commits to a remote repository.

## Syntax and example
```bash
git push -u origin main
```

## Explanation and usage
`-u` sets upstream tracking for the branch. Push may be rejected if remote history has commits you do not have. Integrate remote changes first. Avoid force push on shared branches; `--force-with-lease` is safer than `--force` but still rewrites remote history.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git push helps us send local commits to a remote repository.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
