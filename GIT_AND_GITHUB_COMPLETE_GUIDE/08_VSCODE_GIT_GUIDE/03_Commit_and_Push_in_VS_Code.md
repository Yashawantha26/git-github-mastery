# Commit and Push in VS Code
1. Edit and save a file.
2. Open Source Control and inspect the diff.
3. Stage a file with the `+` action.
4. Enter a meaningful commit message and select Commit.
5. Use Sync Changes/Push or the terminal `git push`.

Terminal equivalent:
```bash
git status
git add README.md
git commit -m "Update project overview"
git push
```
If there is no upstream branch, set it with `git push -u origin main` (adjust branch name). Review what is staged before committing.
