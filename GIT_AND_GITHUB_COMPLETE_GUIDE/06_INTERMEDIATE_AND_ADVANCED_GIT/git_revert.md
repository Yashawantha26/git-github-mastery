# git revert
## What it does
Create a new commit that reverses the changes introduced by an earlier commit.

## Syntax and example
```bash
git revert <commit-hash>
```

## Explanation and usage
Usually the safer undo for published/shared history because it adds a new commit rather than removing old commits. Review the diff and resolve conflicts if necessary.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git revert helps us create a new commit that reverses the changes introduced by an earlier commit.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
