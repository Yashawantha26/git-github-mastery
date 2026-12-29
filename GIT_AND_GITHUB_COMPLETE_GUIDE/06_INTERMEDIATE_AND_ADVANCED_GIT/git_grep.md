# git grep
## What it does
Search tracked repository content for matching text.

## Syntax and example
```bash
git grep -n "TODO"
```

## Explanation and usage
Searches files in the repository index or specified tree. Use normal shell search tools for arbitrary untracked files.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git grep helps us search tracked repository content for matching text.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
