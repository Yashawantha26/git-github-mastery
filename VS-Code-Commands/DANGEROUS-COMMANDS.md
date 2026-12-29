# Dangerous Commands — Read Before Running

This file highlights commands that can delete files, discard work, or disrupt running programs. Use them only when you understand the exact target.

## Filesystem deletion
| Command | Risk | Safer procedure |
|---|---|---|
| `Remove-Item path -Recurse` | Deletes a folder tree | `Get-Location`; `Get-ChildItem path`; confirm target; back up first |
| `Remove-Item path -Recurse -Force` | Recursive forced deletion, including hidden/read-only items where permitted | Avoid `-Force` unless required; inspect exact path |
| `del /S /Q ...` / `rmdir /S /Q ...` | CMD recursive quiet deletion | Do not use `/Q` until target is confirmed |
| `rm -rf path` | Bash recursive forced deletion | Check `pwd` and `ls -la path`; never run with uncertain variables |
| `Remove-Item *.log` | Deletes all matching files in current directory | Preview: `Get-ChildItem *.log`; narrow the path |

Never run broad deletion against a drive root, home directory, project root or system folder unless you have a verified recovery plan.

## Git data loss
| Command | What can be lost | Safer alternative |
|---|---|---|
| `git reset --hard` | Tracked uncommitted changes and branch-tip changes | `git status`, make a backup branch, use `--soft`/`--mixed` when suitable |
| `git clean -fd` | Untracked files and directories | Preview with `git clean -nd` |
| `git clean -fdx` | Also removes ignored files such as local build output and sometimes local environments | Avoid unless you intentionally want all ignored/untracked content removed |
| `git branch -D name` | Deletes branch even if not merged | Use `git branch -d name` first |
| `git push --force` | Can overwrite remote branch history | Prefer `--force-with-lease` only when rewriting is explicitly coordinated; avoid on shared branches |
| `git rebase` on published branch | Rewrites commit IDs and can disrupt collaborators | Coordinate first; use merge for shared history |

## Process termination
`Stop-Process -Force`, `taskkill /F`, or killing by broad process name may close applications and lose unsaved work. Identify the process and PID first, then stop only the intended development process.

## Safe preflight checklist
```powershell
Get-Location
Get-ChildItem -Force
Test-Path .\target-folder
```
For Git:
```powershell
git status
git diff
git diff --staged
git log --oneline -5
```
If you are unsure what a command will remove or rewrite, do not run it. Make a backup or ask for help first.
