# Module 04: Branching and Merging

[← GitHub Fundamentals](../03-GitHub-Fundamentals/README.md) · [Home](../README.md) · [Next: Advanced Git →](../05-Advanced-Git/README.md)

## Introduction
Branches let you build a feature or fix a bug without disturbing working code. **Analogy:** a photocopy of a draft that you can scribble on, then merge the good edits back.

## Learning objectives
- Create, switch, list and delete branches.
- Explain fast-forward and three-way merges.
- Resolve merge conflicts calmly.
- Name branches and protect important ones.

## Detailed explanations

### What is a branch?
A branch is a lightweight pointer to a commit. Committing moves the current branch forward. `HEAD` points to the current branch.

### Working with branches
```bash
git branch                      # list
git switch -c feature/login     # create and switch
git switch main                 # go back
git switch -                    # previous branch
git branch -m old new           # rename
git branch -d feature/login     # delete if merged
git push origin --delete feature/login
```
`git checkout` does both switching and restoring files. `git switch` and `git restore` are clearer.

### Fast-forward merge
If `main` has not moved since you branched, Git only slides the pointer forward.

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    commit id: "C"
    commit id: "D"
```
Merging `feature` into `main` here simply moves `main` to `D`.

### Three-way merge
If both branches have new commits, Git compares the two tips with their common ancestor and creates a **merge commit** with two parents.

```mermaid
gitGraph
    commit id: "A"
    branch feature
    commit id: "C"
    checkout main
    commit id: "B"
    merge feature id: "M"
```
Use `git merge --no-ff` to force a merge commit, or `--ff-only` to refuse one.

### Merge conflicts
A conflict happens when both sides change the same lines, or one edits a file the other deletes. Git marks the file:

```text
<<<<<<< HEAD
color: blue;
=======
color: green;
>>>>>>> feature/theme
```

**Resolve it:**
1. `git status` lists conflicted files.
2. Edit each file to the correct final content and remove all markers.
3. Test the program.
4. `git add <file>`
5. `git commit` (or `git merge --continue`)

To give up: `git merge --abort`. To take one side of a whole file: `git checkout --ours <file>` or `--theirs <file>`. During a rebase these are reversed: "ours" is the branch you are rebasing onto.

`git config --global merge.conflictstyle zdiff3` (Git 2.35+) also shows the original text, which makes decisions easier.

### Branch naming

| Prefix | Use | Example |
|---|---|---|
| `feature/` | New work | `feature/user-profile` |
| `bugfix/` | Normal fix | `bugfix/cart-total` |
| `hotfix/` | Urgent production fix | `hotfix/login-500` |
| `release/` | Release preparation | `release/2.0.0` |
| `docs/` | Documentation | `docs/setup-guide` |

Use lower case, hyphens and an issue number if you have one: `feature/42-dark-mode`.

### Main and development branches
`main` holds releasable code. Some teams add `develop` to collect features before a release (see [Module 07](../07-Professional-Workflows/README.md)).

### Branch protection
In **Settings → Branches** or **Rules → Rulesets** you can require pull requests, approvals and passing checks, and block force pushes and deletion. Availability on private repositories depends on your GitHub plan.

## Important terminology

| Term | Meaning |
|---|---|
| Merge base | Common ancestor of two branches |
| Merge commit | Commit with two or more parents |
| Conflict markers | `<<<<<<<`, `=======`, `>>>>>>>` |
| Feature branch | Short-lived branch for one task |

## Commands and syntax

| Command | Syntax |
|---|---|
| Branch | `git branch [name] [-d\|-D\|-m]` |
| Switch | `git switch [-c] <branch>` |
| Checkout | `git checkout [-b] <branch>` |
| Merge | `git merge [--no-ff\|--ff-only] <branch>` |
| Abort | `git merge --abort` |

## Examples
```bash
git branch --merged            # safe to delete
git branch --no-merged         # still has unique work
git merge-base main feature/login
```

## Practical demonstration: make and fix a conflict
```bash
mkdir conflict-demo && cd conflict-demo && git init -b main
echo "color: black" > theme.txt && git add . && git commit -m "Add theme"
git switch -c feature/green
echo "color: green" > theme.txt && git commit -am "Use green"
git switch main
echo "color: blue" > theme.txt && git commit -am "Use blue"
git merge feature/green        # CONFLICT
echo "color: teal" > theme.txt
git add theme.txt
git commit -m "Merge feature/green, choose teal"
git log --oneline --graph
```

## Common errors

| Problem | Fix |
|---|---|
| `local changes would be overwritten` | Commit or stash first |
| `branch is not fully merged` | Merge it, or `-D` if you are sure |
| Committed to `main` by mistake | See below |

```bash
git branch feature/oops        # keep the commit
git reset --hard HEAD~1        # only if not pushed and the tree is clean
git switch feature/oops
```

## Best practices
- Keep branches short-lived and focused.
- Update from `main` often.
- Delete merged branches.
- Never commit conflict markers: check with `git diff --check`.

## Interview questions
1. **Fast-forward vs three-way merge?** Pointer move vs new commit with two parents.
2. **Why do conflicts happen?** Git cannot choose between overlapping changes.
3. **`switch` vs `checkout`?** `switch` only changes branches.
4. **What is a detached HEAD?** HEAD points at a commit instead of a branch.

## Module summary
Branch per task, merge when ready, and resolve conflicts by producing the correct final content.

## Practice exercises
1. Do a fast-forward merge, then a `--no-ff` merge, and compare graphs.
2. Create a conflict in two files and resolve it.
3. Rename and delete a remote branch.
4. Protect `main` on a test repository and try to push directly.

---
[← GitHub Fundamentals](../03-GitHub-Fundamentals/README.md) · [Home](../README.md) · [Next: Advanced Git →](../05-Advanced-Git/README.md)
