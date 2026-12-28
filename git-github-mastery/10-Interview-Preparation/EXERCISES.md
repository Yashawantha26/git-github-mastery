# 50 Practical Git Exercises

[Module 10](README.md) · [Home](../README.md) · [Scenarios →](SCENARIOS-AND-CHALLENGES.md)

Use a throwaway folder. Each line gives the task and a **check** that proves success.

## Beginner (1–17)
1. Set your name and email. **Check:** `git config --get user.email`.
2. Create a repository with branch `main`. **Check:** `git status`.
3. Commit `README.md`. **Check:** one line in `git log --oneline`.
4. Create two files and commit them separately. **Check:** three commits.
5. Modify a file and view the difference. **Check:** `git diff` shows it.
6. Stage it and view it again. **Check:** `git diff --staged`.
7. Unstage it. **Check:** `git status` shows "not staged".
8. Discard it. **Check:** clean tree.
9. Ignore `*.log`. **Check:** `git check-ignore -v a.log`.
10. Stop tracking a file but keep it. **Check:** `git ls-files`.
11. Rename a file with Git. **Check:** `git show --stat` shows a rename.
12. Delete a file with Git and commit. **Check:** `git log --diff-filter=D`.
13. Show only the last three commits. **Check:** `-n 3`.
14. Inspect the first commit. **Check:** `git rev-list --max-parents=0 HEAD`.
15. Fix a commit message. **Check:** new message in the log.
16. Preview and delete untracked files. **Check:** clean status.
17. Create an alias `st`. **Check:** `git st`.

## Intermediate (18–34)
18. Create and switch to a branch. **Check:** `git branch --show-current`.
19. Fast-forward merge it. **Check:** no merge commit.
20. Make a `--no-ff` merge. **Check:** graph shows a fork and join.
21. Create and resolve a conflict. **Check:** no markers; `git diff --check`.
22. Start a conflicting merge and abort. **Check:** clean tree.
23. Delete a merged branch. **Check:** `git branch`.
24. Push a project to GitHub. **Check:** files visible online.
25. Clone it to another folder. **Check:** `git remote -v`.
26. Commit in the clone, push, then pull in the original. **Check:** same hash.
27. Fetch and list incoming commits. **Check:** `git log main..origin/main`.
28. Push a new branch with upstream. **Check:** `git branch -vv`.
29. Stash including untracked files. **Check:** `git stash list`.
30. Apply the stash on another branch. **Check:** changes appear.
31. Tag `v1.0.0` and push it. **Check:** `git ls-remote --tags origin`.
32. Revert a commit. **Check:** new "Revert" commit.
33. Use `reset --soft` to combine two commits. **Check:** one commit.
34. Find who changed line 1. **Check:** `git blame -L 1,1 <file>`.

## Advanced (35–50)
35. Rebase a feature branch on `main`. **Check:** linear graph.
36. Resolve a conflict during rebase. **Check:** `rebase --continue` completes.
37. Squash three commits. **Check:** log shows one.
38. Reword an older commit. **Check:** message changed.
39. Split one commit into two with `edit`. **Check:** two commits.
40. Use `--fixup` with `--autosquash`. **Check:** fix folded in.
41. Cherry-pick a fix. **Check:** same change on both branches.
42. Recover a commit after `reset --hard`. **Check:** file returns.
43. Recover a deleted branch. **Check:** commits visible.
44. Find a bad commit with bisect. **Check:** correct hash.
45. Automate bisect with a script. **Check:** `git bisect run`.
46. Add a second worktree. **Check:** `git worktree list`.
47. Write a `pre-commit` hook rejecting `TODO`. **Check:** commit fails.
48. Search history for a string. **Check:** `git log -S`.
49. Sync a fork with upstream. **Check:** not behind.
50. Release with a changelog and a GitHub Release. **Check:** release page shows the tag.
