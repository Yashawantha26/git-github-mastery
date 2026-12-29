# Daily Git Workflow — One-Page Explanation
1. **Start clean:** `git status` and confirm the branch with `git branch --show-current`.
2. **Update:** `git switch main` then `git pull` (if your team uses `main` and the remote is configured).
3. **Branch:** `git switch -c feature/short-description`.
4. **Work:** edit files and run tests.
5. **Review:** `git status` and `git diff`.
6. **Stage:** `git add <specific-files>`.
7. **Inspect staged content:** `git diff --staged`.
8. **Commit:** `git commit -m "Describe the change"`.
9. **Publish:** `git push -u origin feature/short-description`.
10. **Collaborate:** open a pull request, respond to review and checks, then merge according to team policy.
11. **Clean up:** update local `main`; delete a feature branch only when it is no longer needed.

Flow: **Working directory → staging area → local repository → remote repository**. Fetch downloads; pull downloads and integrates; push uploads local commits.
