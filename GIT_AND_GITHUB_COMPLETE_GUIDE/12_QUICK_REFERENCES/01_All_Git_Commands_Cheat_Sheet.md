# Git Commands Cheat Sheet
| Command | Purpose | Example | Risk |
|---|---|---|---|
| `git --version` | Show version | `git --version` | Safe |
| `git help` | Help topics | `git help status` | Safe |
| `git config` | Configure Git | `git config --global user.name "Name"` | Low |
| `git init` | Initialize repo | `git init` | Low |
| `git status` | Show state | `git status` | Safe |
| `git add` | Stage changes | `git add README.md` | Low |
| `git commit` | Save snapshot | `git commit -m "Message"` | Low |
| `git log` | View history | `git log --oneline` | Safe |
| `git show` | Inspect commit | `git show HEAD` | Safe |
| `git diff` | Compare changes | `git diff --staged` | Safe |
| `git restore` | Restore/unstage | `git restore --staged file` | Can discard edits without `--staged` |
| `git rm` | Remove tracked file | `git rm file` | Stages deletion |
| `git mv` | Move tracked file | `git mv a b` | Low |
| `git remote` | Manage remotes | `git remote -v` | Low |
| `git clone` | Copy repository | `git clone URL` | Low |
| `git fetch` | Download remote refs | `git fetch origin` | Safe |
| `git pull` | Fetch and integrate | `git pull` | May merge/rebase |
| `git push` | Send commits | `git push` | Shared remote changes |
| `git branch` | Manage branches | `git branch feature` | Deletion can lose reference |
| `git switch` | Switch branch | `git switch main` | Check uncommitted work |
| `git checkout` | Older switch/restore command | `git checkout main` | Context-dependent |
| `git merge` | Combine branch | `git merge feature` | May conflict |
| `git rebase` | Replay commits | `git rebase main` | Rewrites commit IDs |
| `git stash` | Save temporary work | `git stash push -m "WIP"` | Applying may conflict |
| `git tag` | Name a commit | `git tag -a v1.0 -m "Release"` | Published tags need care |
| `git reset` | Move branch/index | `git reset --soft HEAD~1` | `--hard` destructive |
| `git revert` | Reverse via new commit | `git revert HASH` | May conflict |
| `git cherry-pick` | Apply one commit | `git cherry-pick HASH` | May conflict |
| `git reflog` | Inspect ref movement | `git reflog` | Safe |
| `git bisect` | Binary-search bug | `git bisect start` | Changes checked-out revision |
| `git blame` | Show line history | `git blame file` | Safe |
| `git clean` | Remove untracked files | `git clean -nd` | Actual clean destructive |
| `git archive` | Export tracked tree | `git archive --format=zip HEAD` | Low |
| `git shortlog` | Summarize commits | `git shortlog -sn` | Safe |
| `git grep` | Search tracked files | `git grep "TODO"` | Safe |
| `git ls-files` | List tracked files | `git ls-files` | Safe |

**Always preview:** `git clean -nd` before `git clean -fd`. **Avoid casual history rewriting:** `git reset --hard` and force push can remove work or affect collaborators.
