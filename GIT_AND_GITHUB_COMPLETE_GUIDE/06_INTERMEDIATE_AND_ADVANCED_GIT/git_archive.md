# git archive
## What it does
Create an archive of a tree, such as a source snapshot.

## Syntax and example
```bash
git archive --format=zip --output=source.zip HEAD
```

## Explanation and usage
Exports tracked content from a commit/tree, not the `.git` history. Useful for source snapshots.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git archive helps us create an archive of a tree, such as a source snapshot.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
