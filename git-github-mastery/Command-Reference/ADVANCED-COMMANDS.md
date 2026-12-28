# Advanced Git Commands

[Home](../README.md) · [Cheat Sheet](COMMANDS-CHEATSHEET.md) · [Basic](BASIC-COMMANDS.md) · [Intermediate](INTERMEDIATE-COMMANDS.md) · [Advanced](ADVANCED-COMMANDS.md)

Quick lookup table. Select a command for its explanation, example and output.

| Command | Purpose |
|---|---|
| [`git rebase`](COMMANDS-CHEATSHEET.md#44-git-rebase) | Replay commits on a new base |
| [`git rebase -i`](COMMANDS-CHEATSHEET.md#45-git-rebase--i) | Edit, reorder or squash commits |
| [`git commit --fixup + autosquash`](COMMANDS-CHEATSHEET.md#46-git-commit---fixup--autosquash) | Squash a fix into an earlier commit |
| [`git rebase --continue / --abort`](COMMANDS-CHEATSHEET.md#47-git-rebase---continue----abort) | Finish or cancel a stopped rebase |
| [`git cherry-pick`](COMMANDS-CHEATSHEET.md#48-git-cherry-pick) | Copy one commit to this branch |
| [`git reflog`](COMMANDS-CHEATSHEET.md#49-git-reflog) | See where HEAD has been |
| [`git branch <name> <commit>`](COMMANDS-CHEATSHEET.md#50-git-branch-name-commit) | Recover a lost commit |
| [`git bisect`](COMMANDS-CHEATSHEET.md#51-git-bisect) | Find the commit that introduced a bug |
| [`git push --force-with-lease`](COMMANDS-CHEATSHEET.md#52-git-push---force-with-lease) | Overwrite a remote branch with a safety check |
| [`git switch --detach`](COMMANDS-CHEATSHEET.md#53-git-switch---detach) | Look at an old commit |
| [`git restore --source`](COMMANDS-CHEATSHEET.md#54-git-restore---source) | Take a file from another commit |
| [`git log -S`](COMMANDS-CHEATSHEET.md#55-git-log--s) | Find when a string was added or removed |
| [`git grep`](COMMANDS-CHEATSHEET.md#56-git-grep) | Search tracked files |
| [`git worktree`](COMMANDS-CHEATSHEET.md#57-git-worktree) | Check out a second branch in another folder |
| [`git config alias`](COMMANDS-CHEATSHEET.md#58-git-config-alias) | Create shortcuts |
| [`git config rerere.enabled`](COMMANDS-CHEATSHEET.md#59-git-config-rerereenabled) | Reuse recorded conflict resolutions |
| [`git fsck`](COMMANDS-CHEATSHEET.md#60-git-fsck) | Check repository integrity |
| [`git filter-repo`](COMMANDS-CHEATSHEET.md#61-git-filter-repo) | Remove data from all history |

## Clean-up and recovery routine

```bash
git branch backup/before-rebase
git fetch
git rebase -i origin/main
git push --force-with-lease
# if something went wrong:
git reflog
git reset --hard backup/before-rebase   # only with a clean working tree
```

## Drills

1. Squash three commits into one.
2. Delete a branch with `-D` and recover it from the reflog.
3. Use `git bisect run` to find a broken commit.
