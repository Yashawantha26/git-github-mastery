# Common Git Errors and Solutions

[Home](../README.md) · [Cheat Sheet](../Command-Reference/COMMANDS-CHEATSHEET.md)

**Start here:** run `git status` and read the whole message. Before any risky fix, run `git branch backup` to keep your commits safe.

## Setup

| Error | Cause | Solution |
|---|---|---|
| `git: command not found` / `'git' is not recognized` | Not installed or not on PATH | Install and reopen the terminal |
| `Author identity unknown` | No name or email | `git config --global user.name "..."` and `user.email` |
| `not a git repository` | Wrong folder | `cd` to the project, or `git init` |
| `detected dubious ownership` | Folder owned by another user | If you trust it: `git config --global --add safe.directory <path>` |

## Staging and committing

| Error | Cause | Solution |
|---|---|---|
| `nothing to commit, working tree clean` | No changes | Save the file; check the folder |
| `pathspec '...' did not match` | Wrong name or branch | `ls`, `git branch -a` |
| `LF will be replaced by CRLF` | Line-ending conversion (a warning) | Set `core.autocrlf` or add `.gitattributes` with `* text=auto` |
| `index.lock: File exists` | Another Git process, or one crashed | Close other Git tools; only then delete `.git/index.lock` |

## Remotes and authentication

| Error | Cause | Solution |
|---|---|---|
| `remote origin already exists` | Already added | `git remote set-url origin <url>` |
| `'origin' does not appear to be a git repository` | No remote | `git remote add origin <url>` |
| `repository not found` | Wrong URL or no access | Check URL, account and permissions |
| `Authentication failed` | Password or expired token | New token or credential manager |
| `Permission denied (publickey)` | SSH key not offered or not added | `ssh-add -l`, `ssh -T git@github.com` |
| `failed to push some refs` (`fetch first`) | Remote is ahead | `git pull --rebase`, then `git push` |
| `no upstream branch` | New branch | `git push -u origin <branch>` |
| `src refspec ... does not match any` | No commit, or wrong branch name | Commit; check `git branch` |
| `GH001: Large files detected` | File over 100 MB | Remove it from history; use Git LFS |
| `GH013: Repository rule violations` | Rule or detected secret | Read the listed rule; remove and rotate any secret |

## Branching, merging and pulling

| Error | Cause | Solution |
|---|---|---|
| `CONFLICT (content)` | Overlapping edits | Edit, `git add`, commit; or `git merge --abort` |
| `Your local changes would be overwritten` | Uncommitted edits | Commit or `git stash` |
| `untracked working tree files would be overwritten` | Same file exists untracked | Move or rename your copy |
| `refusing to merge unrelated histories` | Two separate first commits | If intended: `git pull origin main --allow-unrelated-histories` |
| `Need to specify how to reconcile divergent branches` | No pull strategy | `git pull --rebase` or `git config pull.rebase false` |
| `branch is not fully merged` | Unique commits | Merge first, or `-D` if sure |
| `You are in 'detached HEAD' state` | Checked out a commit | `git switch -c <name>` to keep work, or `git switch -` |

## Stuck states

| State | Continue | Cancel |
|---|---|---|
| Merge | `git merge --continue` | `git merge --abort` |
| Rebase | `git rebase --continue` | `git rebase --abort` |
| Cherry-pick | `git cherry-pick --continue` | `git cherry-pick --abort` |
| Revert | `git revert --continue` | `git revert --abort` |
| Bisect | `git bisect good` / `bad` | `git bisect reset` |

**Vim opened?** `Esc`, then `:wq` to save or `:cq` to abort with an error.

## Recovery
- Lost commit: `git reflog`, then `git branch rescue <hash>`.
- Deleted file not yet committed: `git restore <file>`.
- Wrong `git init` in the home folder: confirm the path, then remove only that `.git` folder. This deletes its history.
