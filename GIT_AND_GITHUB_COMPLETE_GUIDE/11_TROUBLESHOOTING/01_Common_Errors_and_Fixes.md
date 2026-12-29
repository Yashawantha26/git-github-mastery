# 01 Common Errors and Fixes

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## `git` is not recognized
Git is not installed or is not on PATH. Install from git-scm.com, open a new terminal and run `git --version`.

## Author identity unknown
Set `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`.

## fatal: not a git repository
Use `cd` to enter the repository folder; verify with `git status` and check for the `.git` directory.

## remote origin already exists
Run `git remote -v`; use `git remote set-url origin URL` if the existing remote should be changed, rather than adding a duplicate.

## src refspec main does not match any
Check `git branch --show-current` and `git log`; make an initial commit and push the actual branch name. A branch may not yet have a commit.

## rejected (fetch first) / non-fast-forward
Run `git fetch origin`, inspect `git log --oneline --graph --all`, then integrate the remote branch with the team's chosen merge/rebase approach. Do not force push without understanding the impact.

## authentication failed / permission denied
Verify account access, remote URL, credential manager or SSH key setup. Do not use an account password as an HTTPS token or share credentials.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
