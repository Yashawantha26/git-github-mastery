# Command Comparison Table
| Need | Command | What it changes |
|---|---|---|
| Download remote updates only | `git fetch` | Remote-tracking refs and objects |
| Download and integrate | `git pull` | Current branch may be merged/rebased |
| Stage selected edits | `git add` | Index |
| Save staged snapshot | `git commit` | Local repository history |
| Unstage file | `git restore --staged` | Index |
| Discard unstaged file edits | `git restore` | Working tree; can lose edits |
| Reverse a published commit | `git revert` | Adds a new commit |
| Move branch pointer | `git reset` | Branch and optionally index/worktree |
| Combine histories | `git merge` | Current branch history |
| Replay commits | `git rebase` | Rewrites replayed commit IDs |
| Temporary work storage | `git stash` | Stash list and working tree |
