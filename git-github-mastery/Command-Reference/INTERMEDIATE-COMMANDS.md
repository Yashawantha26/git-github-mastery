# Intermediate Git Commands

[Home](../README.md) · [Cheat Sheet](COMMANDS-CHEATSHEET.md) · [Basic](BASIC-COMMANDS.md) · [Intermediate](INTERMEDIATE-COMMANDS.md) · [Advanced](ADVANCED-COMMANDS.md)

Quick lookup table. Select a command for its explanation, example and output.

| Command | Purpose |
|---|---|
| [`git checkout`](COMMANDS-CHEATSHEET.md#23-git-checkout) | Older command to switch branches or restore files |
| [`git branch -d`](COMMANDS-CHEATSHEET.md#24-git-branch--d) | Delete a branch |
| [`git merge --no-ff`](COMMANDS-CHEATSHEET.md#25-git-merge---no-ff) | Always create a merge commit |
| [`git merge --abort`](COMMANDS-CHEATSHEET.md#26-git-merge---abort) | Cancel a conflicted merge |
| [`git fetch`](COMMANDS-CHEATSHEET.md#27-git-fetch) | Download without changing your files |
| [`git push -u`](COMMANDS-CHEATSHEET.md#28-git-push--u) | Push a new branch and set its upstream |
| [`git remote set-url`](COMMANDS-CHEATSHEET.md#29-git-remote-set-url) | Change a remote's address |
| [`git tag`](COMMANDS-CHEATSHEET.md#30-git-tag) | Mark a release |
| [`git push <tag>`](COMMANDS-CHEATSHEET.md#31-git-push-tag) | Publish a tag |
| [`git stash`](COMMANDS-CHEATSHEET.md#32-git-stash) | Put unfinished work aside |
| [`git stash pop`](COMMANDS-CHEATSHEET.md#33-git-stash-pop) | Bring stashed work back |
| [`git commit --amend`](COMMANDS-CHEATSHEET.md#34-git-commit---amend) | Fix the latest commit |
| [`git revert`](COMMANDS-CHEATSHEET.md#35-git-revert) | Undo a commit safely |
| [`git reset --soft`](COMMANDS-CHEATSHEET.md#36-git-reset---soft) | Undo commits, keep changes staged |
| [`git reset --mixed`](COMMANDS-CHEATSHEET.md#37-git-reset---mixed) | Undo commits, keep changes unstaged |
| [`git reset --hard`](COMMANDS-CHEATSHEET.md#38-git-reset---hard) | Discard commits and changes |
| [`git clean`](COMMANDS-CHEATSHEET.md#39-git-clean) | Delete untracked files |
| [`git blame`](COMMANDS-CHEATSHEET.md#40-git-blame) | See who last changed each line |
| [`git shortlog`](COMMANDS-CHEATSHEET.md#41-git-shortlog) | Summarise commits by author |
| [`ssh-keygen`](COMMANDS-CHEATSHEET.md#42-ssh-keygen) | Create an SSH key pair |
| [`ssh -T git@github.com`](COMMANDS-CHEATSHEET.md#43-ssh--t-gitgithubcom) | Test SSH login to GitHub |

## Feature branch routine

```bash
git switch main && git pull
git switch -c feature/profile
# work and commit
git fetch
git merge origin/main
git push -u origin feature/profile
# open a pull request on GitHub
```

## Drills

1. Stash an edit, switch branches, come back and pop it.
2. Revert a commit and read the new history.
3. Compare the three reset modes on a practice repository.
