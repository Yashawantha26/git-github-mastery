# Upload a Local Project to GitHub
1. Create a new repository on GitHub. For this sequence, leave README, license and .gitignore initialization unchecked so the remote starts empty.
2. In the local project:
```bash
git init
git add .
git commit -m "Initial project commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```
3. Refresh the GitHub repository page and verify the files and commit.

If the remote already contains a README or other commit, histories may be unrelated or the push may be rejected. Do not blindly force push. Fetch and inspect the remote, then decide whether to merge/rebase or recreate the empty remote. Add a `.gitignore` before staging secrets, dependencies or build outputs.
