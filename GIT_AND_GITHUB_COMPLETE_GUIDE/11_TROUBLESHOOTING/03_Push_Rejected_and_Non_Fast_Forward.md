# 03 Push Rejected and Non Fast Forward

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## Push rejected: remote contains work
Fetch and inspect remote changes first. Integrate them, resolve conflicts if needed, then push again.

## Non-fast-forward update
Your branch tip is not a descendant of the remote tip. Merge or rebase the remote updates according to team policy; do not overwrite others' commits casually.

## Unrelated histories
This can happen when both local and remote repositories were initialized independently. Inspect both histories and decide deliberately whether to combine them. Avoid adding `--allow-unrelated-histories` blindly.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
