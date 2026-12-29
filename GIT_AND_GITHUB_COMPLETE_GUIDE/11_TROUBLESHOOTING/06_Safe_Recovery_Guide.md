# 06 Safe Recovery Guide

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## Accidentally staged a file
Use `git restore --staged <file>` to unstage while keeping working-tree content.

## Accidentally committed a file
If not shared, inspect history and choose a careful correction. If shared, use a new corrective commit or `git revert`; do not rewrite shared history casually.

## Accidentally deleted a tracked file
If deletion is not committed and you want the index version, `git restore <file>` may restore it. If committed, restore from a known commit with care and commit the recovery.

## Lost branch pointer after reset
Inspect `git reflog`, identify the prior commit hash, and create a recovery branch with `git switch -c recovery <hash>`. Verify before changing anything else.

## Untracked files
`git status` lists them. Add only intended files; use `.gitignore` for generated files. `git clean` can delete untracked files, so preview with `git clean -nd` first.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
