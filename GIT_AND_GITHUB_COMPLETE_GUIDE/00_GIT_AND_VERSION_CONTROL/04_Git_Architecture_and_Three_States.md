# Git Architecture and Three States
## Definition
Git commonly describes file states as modified, staged and committed. The working tree contains checked-out files; the index (staging area) records what will go into the next commit; the repository stores commits.

## Simple analogy
The staging area is like preparing a parcel: you choose exactly which changes go into the next snapshot.

## Example
```bash
Working directory → git add → staging area → git commit → local repository → git push → remote repository
```

## Important details
Use `git status` to inspect state. A file can have staged and unstaged changes at the same time.

## Explain it in a workshop
“Git Architecture and Three States is part of the foundation of Git. It helps us understand how project changes are recorded and shared.”
## Related reading
- [Start Here](../START_HERE.md)
- [Git command cheat sheet](../12_QUICK_REFERENCES/01_All_Git_Commands_Cheat_Sheet.md)
