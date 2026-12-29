# 06 — Git Basics

Git is a distributed version-control system. It records snapshots (commits) and lets you compare, branch and restore project history. Git works locally; GitHub is a hosting/collaboration service.

## Initial configuration
```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list --show-origin
```
Use an email you are comfortable associating with commits; GitHub offers privacy options. `--global` applies to your user account; omit it for repository-local configuration.

## First local repository
```powershell
cd C:\path\to\MyProject
git init
git status
git add README.md
git add .
git status
git commit -m "Initial project structure"
git log --oneline --decorate
```

## Core command reference
| Command | Purpose | Example / note |
|---|---|---|
| `git --version` | Check installed Git | `git --version` |
| `git config` | Read/write settings | `git config --global core.editor "code --wait"` |
| `git init` | Initialise repository | `git init` |
| `git status` | Show working tree/staging state | `git status --short` |
| `git add` | Stage changes | `git add file.txt`; `git add .` stages current-directory changes, including deletions |
| `git commit` | Save staged snapshot | `git commit -m "Add login page"` |
| `git log` | View commit history | `git log --oneline --graph --decorate --all` |
| `git diff` | Compare unstaged changes | `git diff`; staged: `git diff --staged` |
| `git show` | Inspect a commit/object | `git show HEAD` |
| `git branch` | List/create/delete branches | `git branch`; create: `git branch feature` |

## File operations
```powershell
git rm old.txt                 # stage deletion and remove from working tree
git rm --cached .env           # untrack file but keep local copy
git mv old-name.txt new-name.txt
git restore file.txt           # discard unstaged edits to tracked file
git restore --staged file.txt  # unstage; keep working copy
git stash push -m "WIP layout"
git stash list
git stash pop
```
`git clean` removes untracked files and is destructive. Preview first with `git clean -nd`; only then consider `git clean -fd` in a repository where the targets are understood.

## Commit quality
- Make focused commits that describe the change: `Add contact form validation`.
- Do not commit generated files, secrets, credentials, or large build output unless the project specifically requires them.
- Run tests before committing.
- Review `git diff --staged` before `git commit`.

## `.gitignore` example
```gitignore
.env
.venv/
__pycache__/
node_modules/
dist/
*.log
```
Add ignore rules before staging sensitive or generated files. If a secret was committed, deleting it in a later commit does not erase it from history; rotate/revoke the secret immediately.
