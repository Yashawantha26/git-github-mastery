# git reflog
## What it does
Show recent movements of local HEAD and branch references.

## Syntax and example
```bash
git reflog
```

## Explanation and usage
Useful for recovering a recently moved or reset branch pointer. Reflog is local and entries expire according to configuration. Inspect the target before using recovery commands.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git reflog helps us show recent movements of local HEAD and branch references.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
