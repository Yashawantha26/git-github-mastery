# Merge Conflicts
A conflict occurs when Git cannot automatically combine changes, often because branches changed overlapping lines.

1. Run `git status` to see conflicted paths.
2. Open each file and inspect conflict markers:
```text
<<<<<<< HEAD
current branch version
=======
incoming branch version
>>>>>>> feature-branch
```
3. Edit the file to the intended final content and remove all markers.
4. Test the result.
5. Stage resolved files with `git add <file>`.
6. Complete the merge with `git commit` if Git has not already completed it.

Do not simply choose “current” or “incoming” without understanding the code. To cancel a merge in progress, `git merge --abort` is often available; check the status and preserve uncommitted work first.
