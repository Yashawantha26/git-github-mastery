# Module 05: Advanced Git Commands

[← Branching and Merging](../04-Branching-Merging/README.md) · [Home](../README.md) · [Next: GitHub Features →](../06-GitHub-Features/README.md)

## Introduction
These tools let you shape history, move changes between branches and recover from almost any committed mistake.

## Learning objectives
- Rebase, squash and amend safely.
- Use stash, tag, cherry-pick and revert.
- Choose a reset mode correctly.
- Recover with reflog and debug with bisect and blame.

## Detailed explanations

### The golden rule
**Do not rewrite history that other people are using.** Rebase, amend and reset create different commits. On your own unpublished branch this is fine.

### Rebase
Rebase replays your commits on a new base.

```text
Before:  main A---B---E        After:  A---B---E---C'---D'
                   \
         feature    C---D
```

```bash
git switch feature
git fetch
git rebase origin/main
# conflict? fix, git add, git rebase --continue (or --abort)
```

| Merge | Rebase |
|---|---|
| Preserves what happened | Creates a straight line |
| Adds a merge commit | Rewrites commits |
| Safe on shared branches | For private branches |

### Interactive rebase, squash and fixup
```bash
git rebase -i HEAD~3
```
```text
pick   a1b2c3 Add form
squash d4e5f6 Fix typo
fixup  0789ab Fix spacing
```
`pick` keep, `reword` change message, `edit` stop to amend, `squash` combine and edit message, `fixup` combine and discard message, `drop` remove.

### Amend
```bash
git add forgotten.js
git commit --amend --no-edit
git commit --amend --reset-author --no-edit   # fix wrong identity
```

### Stash
```bash
git stash push -u -m "wip: search"
git stash list
git stash show -p stash@{0}
git stash pop
git stash branch new-work stash@{0}
```
In PowerShell, quote the reference: `"stash@{0}"`.

### Tags
```bash
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0
git tag -d v1.2.0                  # local delete
git push origin --delete v1.2.0    # remote delete
```

### Cherry-pick and revert
`git cherry-pick <hash>` copies a change. `git revert <hash>` creates the opposite change. For a merge commit use `git revert -m 1 <merge>`; to merge that branch again later, revert the revert first.

### The three resets

| Mode | Branch moves | Staging area | Working files |
|---|---|---|---|
| `--soft` | yes | kept | kept |
| `--mixed` (default) | yes | reset | kept |
| `--hard` | yes | reset | **reset** |

### Reflog: recovering deleted commits
```bash
git reflog
# e.g. 1a2b3c4 HEAD@{2}: commit: Add payment page
git branch rescue 1a2b3c4
```
For a deleted branch, find its last commit in the reflog and recreate the branch. The reflog is **local** and temporary (by default about 90 days, or 30 for unreachable entries). It cannot restore changes that were never committed or staged.

### Bisect
```bash
git bisect start
git bisect bad                 # current version is broken
git bisect good v1.0.0         # this one worked
# test, then mark: git bisect good / git bisect bad
git bisect reset
```
About 1,000 commits need only about 10 tests. Automate with `git bisect run npm test`.

### Blame
```bash
git blame -L 10,20 app.js
git blame -w -C app.js     # ignore whitespace, follow moved code
```
Then run `git show <hash>` to learn **why**.

## Important terminology

| Term | Meaning |
|---|---|
| Rewriting history | Replacing commits with new ones |
| Squash | Combine commits |
| Dangling commit | Not reachable from any branch or tag |
| Detached HEAD | Not on a branch |

## Commands and syntax

| Command | Syntax |
|---|---|
| Rebase | `git rebase [-i] <base>` |
| Cherry-pick | `git cherry-pick <commit>` |
| Stash | `git stash push\|list\|pop\|apply\|drop` |
| Tag | `git tag -a <name> -m "<msg>"` |
| Revert | `git revert <commit>` |
| Reset | `git reset --soft\|--mixed\|--hard <commit>` |
| Reflog | `git reflog` |
| Bisect | `git bisect start\|good\|bad\|run\|reset` |
| Blame | `git blame <file>` |

## Examples
```bash
git cherry-pick -x 9f8e7d6
git log -S "apiKey" --oneline
git push --force-with-lease      # after rebasing your own branch
```

## Practical demonstration
```bash
mkdir lab && cd lab && git init -b main
echo 1 > n.txt && git add . && git commit -m "one"
echo 2 >> n.txt && git commit -am "two"
git reset --hard HEAD~1        # "two" disappears
git reflog                     # find it
git reset --hard 'HEAD@{1}'    # it is back
```
Then complete [Project 07](../Practical-Projects/PROJECT-07-Undo-and-Recover.md).

## Common errors

| Problem | Fix |
|---|---|
| Rebase conflicts repeat | `git rebase --abort` and merge instead, or enable `rerere` |
| Push rejected after rebase | `git push --force-with-lease` on your own branch only |
| Stash pop conflict | Resolve and `git add`; the stash is kept, so `git stash drop` when done |

## Best practices
- Create a backup branch before a big rebase.
- Prefer `revert` on shared branches.
- Do not use the stash as long-term storage.

## Interview questions
1. **Rebase vs merge?** Rewrite onto a new base vs join histories.
2. **`reset` vs `revert`?** Move the branch back vs add an undoing commit.
3. **What is reflog?** A local record of where references pointed.
4. **Why `--force-with-lease`?** It refuses to overwrite commits you have not seen.

## Module summary
Rewrite private history freely but carefully; correct shared history with new commits; committed work is usually recoverable.

## Practice exercises
1. Squash three commits into one.
2. Cherry-pick a fix onto a release branch.
3. Delete a branch and recover it.
4. Plant a bug among ten commits and find it with bisect.

---
[← Branching and Merging](../04-Branching-Merging/README.md) · [Home](../README.md) · [Next: GitHub Features →](../06-GitHub-Features/README.md)
