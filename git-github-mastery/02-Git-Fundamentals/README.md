# Module 02: Git Fundamentals

[← Introduction](../01-Introduction/README.md) · [Home](../README.md) · [Next: GitHub Fundamentals →](../03-GitHub-Fundamentals/README.md)

## Introduction
This module covers the commands you will use every day: recording changes, reading history and undoing mistakes.

## Learning objectives
- Follow a file through the Git lifecycle.
- Stage, commit, inspect and compare changes.
- Choose the right undo command.
- Write good commit messages and a useful `.gitignore`.

## Detailed explanations

### The file lifecycle

```mermaid
stateDiagram-v2
    [*] --> Untracked
    Untracked --> Staged: git add
    Staged --> Unmodified: git commit
    Unmodified --> Modified: edit
    Modified --> Staged: git add
    Staged --> Modified: git restore --staged
    Unmodified --> Untracked: git rm --cached
```

### Recording changes
`git init` creates a repository. `git status` tells you the state of every file. `git add` selects changes. `git commit` saves them. A file can be staged **and** modified at the same time if you edit it after `git add`.

`git add -p` shows each change block and asks whether to stage it, which helps you make focused commits.

### Reading history
```bash
git log --oneline --graph --all
git log -p -2                       # last two commits with changes
git log --author="Asha" --since="2 weeks ago"
git log -- path/to/file
git show HEAD~1
git diff                            # working directory vs staging
git diff --staged                   # staging vs last commit
git diff main..feature              # between branches
```

### Removing and renaming
`git rm` deletes and stages the deletion. `git mv` renames. Git does not store renames; it detects them by comparing content.

### Undoing: which command?

| Situation | Command | Destroys work? |
|---|---|---|
| Discard an unstaged edit | `git restore <file>` | **Yes** |
| Unstage, keep the edit | `git restore --staged <file>` | No |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` | No |
| Undo last commit, keep changes unstaged | `git reset HEAD~1` | No |
| Undo last commit and changes | `git reset --hard HEAD~1` | **Yes** |
| Undo a pushed commit | `git revert <commit>` | No |
| Delete untracked files | `git clean -n`, then `git clean -f` | **Yes** |

### Commit messages
Use a short summary in the imperative mood (about 50 characters), a blank line, then **why**.

```text
Fix crash when cart is empty

The total was calculated before checking for items.
Return zero early instead.
```

Many teams follow **Conventional Commits**: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`. Example: `feat(auth): add password reset`.

### .gitignore

```gitignore
# dependencies (a folder anywhere in the project)
node_modules/
# every file with this extension
*.log
# secrets
.env
.env.*
# exception: keep the template
!.env.example
# only the build folder at the repository root
/build/
```

Put each comment on its own line. A `#` after a pattern becomes part of the pattern.

`.gitignore` affects only untracked files. To stop tracking a file already committed:
```bash
git rm --cached config.local
echo "config.local" >> .gitignore
git commit -m "Stop tracking local config"
```

### Configuration levels
`--system` (all users), `--global` (your user), `--local` (this repository). Later levels override earlier ones.

```bash
git config --show-origin --get user.email
git config --global alias.st status
git config --global --unset alias.st
```

## Important terminology

| Term | Meaning |
|---|---|
| Tracked | Git knows the file |
| Index | Another name for the staging area |
| Snapshot | The state of all tracked files in a commit |
| `HEAD~n` | n commits back along the first parent |

## Commands and syntax

| Command | Syntax |
|---|---|
| Initialise | `git init` |
| State | `git status -s` |
| Stage | `git add <path>` |
| Commit | `git commit -m "<message>"` |
| History | `git log [options]` |
| Compare | `git diff [--staged]` |
| Inspect | `git show <commit>` |
| Remove / rename | `git rm <file>` / `git mv <old> <new>` |
| Undo | `git restore`, `git reset`, `git clean` |

Full details and real output: [Command Reference](../Command-Reference/COMMANDS-CHEATSHEET.md).

## Examples
```bash
git add index.html style.css
git commit -m "feat: add landing page"
git status -s        # ?? untracked, A added, M modified, D deleted
```

## Practical demonstration

```bash
mkdir todo-app && cd todo-app && git init -b main
echo "- learn git" > todo.md
git add todo.md && git commit -m "Add todo list"
echo "- practise branches" >> todo.md
git diff
git add todo.md && git diff --staged
git commit -m "Add branching task"
git log --oneline
echo "mistake" >> todo.md
git restore todo.md
git status           # clean
```

## Common errors

| Problem | Fix |
|---|---|
| `nothing added to commit` | Run `git add` first |
| `pathspec did not match` | Check spelling and current folder |
| Stuck in an editor (Vim) | Press `Esc`, type `:wq`, press Enter |
| Ignored file still tracked | `git rm --cached <file>` |

## Best practices
- Commit small, related changes.
- Read `git diff --staged` before committing.
- Run `git clean -n` before `-f`.
- Add `.gitignore` in the first commit.

## Interview questions
1. **`git diff` vs `git diff --staged`?** Unstaged changes vs changes waiting to be committed.
2. **`restore` vs `reset`?** `restore` works on files; `reset` mainly moves a branch.
3. **Does `.gitignore` remove tracked files?** No.
4. **What is an atomic commit?** One logical change that can be reviewed or reverted alone.

## Module summary
Check status, review, stage, commit. Use `restore` for files, `reset` for local commits and `revert` for shared commits.

## Practice exercises
1. Make three commits and view them as a graph.
2. Stage only one of two changes in a file with `git add -p`.
3. Rename a file with `git mv` and inspect it with `git show --stat`.
4. Ignore `*.tmp` and prove it with `git check-ignore -v`.
5. Try all three reset modes and record `git status` after each.

---
[← Introduction](../01-Introduction/README.md) · [Home](../README.md) · [Next: GitHub Fundamentals →](../03-GitHub-Fundamentals/README.md)
