# Basic Git Commands

[Home](../README.md) · [Cheat Sheet](COMMANDS-CHEATSHEET.md) · [Basic](BASIC-COMMANDS.md) · [Intermediate](INTERMEDIATE-COMMANDS.md) · [Advanced](ADVANCED-COMMANDS.md)

Quick lookup table. Select a command for its explanation, example and output.

| Command | Purpose |
|---|---|
| [`git --version`](COMMANDS-CHEATSHEET.md#1-git---version) | Check that Git is installed |
| [`git config`](COMMANDS-CHEATSHEET.md#2-git-config) | Set your identity and preferences |
| [`git help`](COMMANDS-CHEATSHEET.md#3-git-help) | Read the manual for a command |
| [`git init`](COMMANDS-CHEATSHEET.md#4-git-init) | Create a new repository |
| [`git clone`](COMMANDS-CHEATSHEET.md#5-git-clone) | Copy an existing repository |
| [`git status`](COMMANDS-CHEATSHEET.md#6-git-status) | Show what changed |
| [`git add`](COMMANDS-CHEATSHEET.md#7-git-add) | Stage changes for the next commit |
| [`git commit`](COMMANDS-CHEATSHEET.md#8-git-commit) | Record a snapshot |
| [`git log`](COMMANDS-CHEATSHEET.md#9-git-log) | View history |
| [`git diff`](COMMANDS-CHEATSHEET.md#10-git-diff) | Compare changes |
| [`git show`](COMMANDS-CHEATSHEET.md#11-git-show) | Inspect one commit |
| [`git rm`](COMMANDS-CHEATSHEET.md#12-git-rm) | Delete a tracked file |
| [`git mv`](COMMANDS-CHEATSHEET.md#13-git-mv) | Rename or move a tracked file |
| [`git restore`](COMMANDS-CHEATSHEET.md#14-git-restore) | Discard changes in the working directory |
| [`git restore --staged`](COMMANDS-CHEATSHEET.md#15-git-restore---staged) | Unstage a file |
| [`git check-ignore`](COMMANDS-CHEATSHEET.md#16-git-check-ignore) | Explain why a file is ignored |
| [`git remote`](COMMANDS-CHEATSHEET.md#17-git-remote) | Manage links to other repositories |
| [`git push`](COMMANDS-CHEATSHEET.md#18-git-push) | Upload commits |
| [`git pull`](COMMANDS-CHEATSHEET.md#19-git-pull) | Download and integrate commits |
| [`git branch`](COMMANDS-CHEATSHEET.md#20-git-branch) | List or create branches |
| [`git switch`](COMMANDS-CHEATSHEET.md#21-git-switch) | Change branch |
| [`git merge`](COMMANDS-CHEATSHEET.md#22-git-merge) | Combine branches |

## Daily routine

```bash
git switch main
git pull
# edit files
git status
git diff
git add .
git commit -m "Describe the change"
git push
```

## Drills

1. Initialise a folder and make two commits.
2. Change a file, view it with `git diff`, then discard it with `git restore`.
3. Add a `.gitignore` and confirm a `.log` file is ignored.
