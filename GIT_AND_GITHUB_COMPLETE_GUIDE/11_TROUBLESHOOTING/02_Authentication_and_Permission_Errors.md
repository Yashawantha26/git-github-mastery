# 02 Authentication and Permission Errors

Use `git status` first. Read the exact message and understand the state before applying a fix. Preserve important work before destructive recovery.

## HTTPS authentication failure
Use GitHub's supported browser/credential-manager flow or a properly scoped token if required. Never paste a token into a repository or public issue.

## SSH permission denied (publickey)
Check that the correct public key is added to GitHub, the SSH agent has the matching private key loaded, and the remote uses the intended SSH URL.

## Repository not found
Check spelling, owner, URL and whether your account has access to a private repository.

## Protected branch rejection
Follow the repository's rules: push a feature branch and open a pull request instead of bypassing protections.

## Safety reminder
Do not run `reset --hard`, `clean -fd`, `push --force` or delete branches merely because an online answer suggests it. Inspect the repository and make a backup when work matters.
