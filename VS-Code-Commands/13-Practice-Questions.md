# 13 — Practice Questions and Exercises

Complete these in a temporary folder. Check your results with `Get-ChildItem`, `tree /F`, `git status` and program output.

## Beginner
1. What is the difference between VS Code and a terminal?
2. Open a terminal and display your current directory.
3. Create `PracticeLab` with `src`, `docs` and `tests` folders.
4. Create `index.html`, `style.css` and `README.md`.
5. Write one line into README, append another line, then display the file.
6. Rename `index.html` to `home.html`.
7. Copy `README.md` to `docs` and verify the copy.
8. Find every `.js` file under the project.

## Intermediate
9. Explain the difference between `Set-Content` and `Add-Content`.
10. Create a Python virtual environment and install a package.
11. Initialise Git and make two commits.
12. Compare staged and unstaged changes using `git diff` and `git diff --staged`.
13. Create a feature branch, commit a change and merge it into `main`.
14. Add a remote and push a branch to GitHub.
15. Explain why `git fetch` does not automatically change your working files.

## Advanced
16. Demonstrate `git revert` and explain why it is safer for shared history than resetting a published branch.
17. Create a merge conflict in a test repository and resolve it.
18. Use `git reflog` to identify a previous branch position in a disposable repository.
19. Create an annotated tag and push it.
20. Explain the difference between merge and rebase, including the effect on commit IDs.

## Mini practical assessment
Build a small HTML page, initialise Git, create a feature branch, make a change, merge it, and publish the repository to GitHub. Submit:
- Project folder tree.
- Screenshot of the running page.
- `git log --oneline --graph --all` output.
- GitHub repository URL (do not include credentials).

## Answer hints
- `pwd` / `Get-Location` prints the current location.
- `Test-Path` verifies a path.
- `git status` shows working tree and staging state.
- `git diff` shows unstaged tracked changes; `git diff --staged` shows staged changes.
- `git fetch` updates remote-tracking refs; merge/rebase/pull integrates changes.
