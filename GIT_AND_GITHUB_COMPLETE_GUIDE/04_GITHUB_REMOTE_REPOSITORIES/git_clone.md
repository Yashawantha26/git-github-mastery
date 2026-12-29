# git clone
## What it does
Create a local copy of an existing repository, including its history.

## Syntax and example
```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

## Explanation and usage
Clone creates a new directory by default and configures the source as `origin`. A clone is a local copy; a GitHub fork is a server-side copy under another account.

## Common mistakes
- Running the command in the wrong repository or branch. Check `git status` first.
- Assuming a command changes the remote when it only changes local state (or vice versa).
- Using destructive options without checking what will be affected.

## Workshop explanation
“git clone helps us create a local copy of an existing repository, including its history.”

## Practice
In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
