# 04 Merge Conflict Fixes

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## Conflict markers remain in file
Edit the file to the intended final version and remove `<<<<<<<`, `=======` and `>>>>>>>` markers.

## Merge still in progress
Run `git status`, stage resolved files, then complete the merge commit if required. Use `git merge --abort` only if you intend to cancel and have considered uncommitted work.

## Conflict during rebase
Resolve, stage, then `git rebase --continue`; use `git rebase --abort` to stop the rebase.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
