# git blame
## What it does
Show the last commit that changed each line of a file.

## Syntax and example
```bash
git blame src/app.py
```

## Explanation and usage
Useful for understanding history, not for assigning blame to people. Lines may have moved or been copied; follow history with log options when needed.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git blame helps us show the last commit that changed each line of a file.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
