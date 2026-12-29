# 08 — Advanced Git

## Branching
```powershell
git branch                         # list local branches
git branch feature/navbar          # create branch
git switch feature/navbar          # switch branch
git switch -c feature/search       # create and switch
git checkout feature/navbar        # older equivalent for switching
git branch -d feature/navbar       # safe delete if merged
git branch -D feature/navbar       # force delete; may discard unique branch reference
git branch -a                      # local and remote-tracking branches
```
Prefer `git switch` for branch switching and `git restore` for file restoration. `checkout` remains useful and widely supported but combines multiple historical behaviours.

## Merge and rebase
**Merge** combines branch histories and may create a merge commit:
```powershell
git switch main
git pull --ff-only
git merge feature/navbar
```
**Rebase** replays commits onto a new base and rewrites commit IDs:
```powershell
git switch feature/navbar
git fetch origin
git rebase origin/main
```
Do not rebase commits that other people already depend on unless the team explicitly coordinates it. After resolving conflicts: `git add <resolved-files>` then `git rebase --continue`; cancel with `git rebase --abort`.

## Cherry-pick
Apply one commit onto the current branch:
```powershell
git log --oneline
git switch release
git cherry-pick <commit-hash>
```
If conflicts occur, resolve files, stage them and run `git cherry-pick --continue`; cancel with `git cherry-pick --abort`.

## Recovery commands and risk
| Command | Effect | Risk / use |
|---|---|---|
| `git restore file` | Discards unstaged edits in tracked file | Destructive to uncommitted edits; inspect `git diff` first |
| `git restore --staged file` | Removes file from index | Keeps working-tree content |
| `git reset --soft HEAD~1` | Moves branch pointer back; keeps changes staged | Useful to redo last commit; do not rewrite shared history casually |
| `git reset --mixed HEAD~1` | Moves pointer; keeps changes in working tree, unstaged | Default reset mode; review status |
| `git reset --hard HEAD~1` | Moves pointer and resets index/worktree | <badge color="danger">High risk</badge> destroys tracked uncommitted work and removes commit from branch tip; use only when certain |
| `git revert <hash>` | Creates a new commit that reverses a prior commit | Preferred for shared/public history |
| `git reflog` | Shows recent local reference movements | Often helps find a commit after reset/rebase; reflog is local and expires eventually |
| `git commit --amend` | Replaces the latest commit | Rewrites commit ID; avoid amending published commits unless coordinated |
| `git clean -nd` | Preview untracked files to remove | Safe preview |
| `git clean -fd` | Deletes untracked files/directories | <badge color="danger">Destructive</badge> inspect preview first |

Examples:
```powershell
git reset --soft HEAD~1
git reset --mixed HEAD~1
git revert <commit-hash>
git commit --amend -m "Improve validation"
git reflog
git reset --hard <known-good-hash>  # only after confirming backup/recovery plan
```

## Stash
```powershell
git stash push -m "WIP before switching"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}  # apply and keep stash entry
git stash pop              # apply and remove if successful
git stash drop stash@{0}
```
Stash is temporary local storage, not a backup strategy. Commit important work.

## Tags
```powershell
git tag                      # list tags
git tag v1.0.0               # lightweight tag
git tag -a v1.0.0 -m "First stable release"  # annotated tag
git show v1.0.0
git push origin v1.0.0
git push origin --tags
```

## Remote and upstream branches
- A **remote** is a named remote repository, often `origin`.
- A **remote-tracking branch** such as `origin/main` records the last fetched state.
- An **upstream branch** is the branch a local branch tracks for default pull/push.
```powershell
git branch -vv
git push -u origin feature/navbar
git branch --set-upstream-to=origin/main main
```

## Detached HEAD
A detached HEAD means you checked out a commit or tag rather than a branch. You can inspect or test safely, but new commits may become hard to find unless you create a branch:
```powershell
git switch -c experiment-from-old-commit
```

## Merge conflict procedure
1. Run `git status` and identify conflicted files.
2. Open each file and resolve `<<<<<<<`, `=======`, `>>>>>>>` sections; choose or combine the intended code.
3. Run tests and inspect the final diff.
4. Stage resolved files: `git add <file>`.
5. Complete the operation: `git commit` for a merge, or `git rebase --continue` for rebase.
6. If uncertain, abort the in-progress merge/rebase using the matching abort command.

## Commit conventions
A useful convention is `type(scope): summary`, for example:
- `feat(auth): add password reset form`
- `fix(api): handle empty response`
- `docs(readme): clarify setup steps`
- `test(cart): cover quantity limits`

Keep the subject concise, imperative and specific. Teams may adopt Conventional Commits or another standard; follow the repository's contribution guide.
