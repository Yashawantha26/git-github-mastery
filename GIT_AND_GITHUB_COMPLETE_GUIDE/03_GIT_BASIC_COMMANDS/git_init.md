# git init
## What it does
Create a new local Git repository in the current directory (or supplied path).

## Syntax and example
```bash
git init
```

## Explanation and usage
Creates a hidden `.git` directory containing repository metadata. Run once when starting version control in a folder. If already a repository, Git reports it is reinitialized; do not delete `.git` casually.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git init helps us create a new local Git repository in the current directory (or supplied path).”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
