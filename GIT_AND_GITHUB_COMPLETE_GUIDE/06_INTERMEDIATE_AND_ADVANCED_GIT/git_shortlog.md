# git shortlog
## What it does
Summarize commits, often grouped by author.

## Syntax and example
```bash
git shortlog -sn
```

## Explanation and usage
Useful for a high-level contribution summary. Counts are based on commit metadata and do not measure quality.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git shortlog helps us summarize commits, often grouped by author.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
