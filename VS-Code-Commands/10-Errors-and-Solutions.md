# 10 — Common Errors and Solutions

| Error | Likely reason | Solution | Prevention |
|---|---|---|---|
| `git is not recognized` | Git missing or not on PATH | Install Git for Windows; restart terminal; run `Get-Command git` | Enable PATH integration during setup |
| `python is not recognized` | Python missing/PATH issue or Windows app alias intercept | Try `py --version`; install Python and enable PATH; check App execution aliases | Use `py` launcher on Windows if available |
| `node is not recognized` | Node.js missing/PATH issue | Install Node.js LTS; restart terminal; `node -v` | Use official installer and verify PATH |
| `npm is not recognized` | Node/npm install incomplete or PATH issue | Reinstall Node.js LTS; check `Get-Command npm` | Install Node and npm together from official distribution |
| `code is not recognized` | VS Code CLI not on PATH | Re-run VS Code installer with PATH option; restart shell; use `code --version` | Install command-line integration |
| `Permission denied` / `Access is denied` | File permissions, protected folder, process lock | Check path/permissions; close application holding file; use a user-owned folder | Avoid protected system directories; elevate only when necessary |
| `Path not found` | Typo, wrong working directory or missing folder | Run `Get-Location`, `Get-ChildItem`, use quoted absolute path | Copy path from Explorer; quote spaces |
| `File already exists` | Name collision | Inspect existing file; choose another name or deliberately update it | Check with `Test-Path` before creation |
| `nothing to commit, working tree clean` | No tracked changes, or changes not saved | Save file; run `git status`; check ignored/untracked files | Save before staging; check `.gitignore` |
| `git push` rejected / non-fast-forward | Remote has commits not present locally | `git fetch`; inspect; integrate with `git pull --rebase` or merge per team policy; then push | Pull/fetch before starting work; coordinate shared branches |
| Authentication failed | Invalid/expired credentials or wrong remote | Use Git Credential Manager browser flow or configure SSH; inspect `git remote -v` | Never embed tokens in URLs or source files |
| Merge conflict | Both branches changed overlapping content | Resolve conflict markers, test, `git add`, finish merge/rebase | Small commits, frequent integration, clear ownership |
| `remote origin already exists` | Remote name already configured | `git remote -v`; use `git remote set-url origin URL` or remove/add intentionally | Check remotes before adding |
| Port already in use | Another process listening on port | Find PID with `Get-NetTCPConnection -LocalPort 8000`; inspect with `Get-Process -Id PID`; stop only if safe or choose another port | Stop dev servers cleanly; use documented ports |
| Missing `package.json` | Running npm in wrong folder or project not initialised | `Get-Location`; `Get-ChildItem`; `cd` into project root or run `npm init -y` if starting from scratch | Run npm commands in directory containing package.json |
| Dependency installation errors | Network, incompatible Node version, lockfile mismatch, permissions | Read first meaningful error; verify Node/npm versions; use `npm ci` when lockfile exists; avoid deleting lockfiles blindly | Pin supported versions; commit lockfile; use clean install |

## Diagnostic sequence
```powershell
Get-Location
Get-ChildItem -Force
git status
Get-Command git,python,py,node,npm,code -ErrorAction SilentlyContinue
```

## Port check example (PowerShell)
```powershell
Get-NetTCPConnection -LocalPort 8000 -State Listen
Get-Process -Id <PID>
```
If you decide to stop the process, confirm it is your development server first: `Stop-Process -Id <PID>`. Do not terminate an unknown system process.

## Git push rejected: safe general sequence
```powershell
git status
git fetch origin
git log --oneline --graph --decorate --all
git pull --rebase origin main
# resolve conflicts if any, then:
git push
```
Use the branch name your team actually uses. Do not force-push a shared branch to bypass a rejection.
