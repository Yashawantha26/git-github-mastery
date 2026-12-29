# Branch and Merge in VS Code
The current branch appears in the status bar. Select it to create or switch branches. You can also use the Source Control menu or terminal:
```bash
git switch -c feature/navbar
git switch main
git merge feature/navbar
```
Check the branch before committing. In a team, use the agreed PR review workflow rather than merging unreviewed work directly.
