# 05 Wrong Commit or Branch

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## Wrong branch
Check `git branch --show-current`. If changes are uncommitted, inspect status before switching. Create/switch to the correct branch and move changes deliberately.

## Wrong commit, not yet shared
Inspect `git log` and `git status`. `git reset` changes branch history; select `--soft` or `--mixed` only after understanding the effect and backing up work.

## Wrong commit already shared
Prefer `git revert <commit>` to add a corrective commit without rewriting shared history.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
