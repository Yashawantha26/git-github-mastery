# Git Hooks and Aliases
**Hooks** are scripts Git can run at certain repository events, such as before a commit or after a merge. They live under `.git/hooks` by default; sample files may be provided. Hooks are local by default and are not automatically shared as executable hooks through ordinary clone operations. Teams often use a tool to manage shared hooks.

**Aliases** shorten commands:
```bash
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate --all"
git st
git lg
```
Avoid aliases that hide risky behavior. Explain the underlying command to teammates.
