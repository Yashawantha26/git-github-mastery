# Git Viva and Workshop Questions

At least 30 short-answer questions for revision. Practise explaining each answer with a command or example.

### 1. What is Git?
A distributed version control system.

### 2. What is version control?
A way to record and manage file changes over time.

### 3. What is GitHub?
A platform for hosting Git repositories and collaboration.

### 4. Is GitHub the same as Git?
No. Git is the tool; GitHub is a hosting/collaboration platform.

### 5. What is a repository?
A project directory and its Git history/metadata.

### 6. What does `git init` do?
Initializes a Git repository.

### 7. What is the staging area?
The index that records changes selected for the next commit.

### 8. What does `git add` do?
Stages changes; it does not create a commit.

### 9. What is a commit?
A recorded snapshot with metadata and a message.

### 10. What is a commit hash?
An object identifier used to identify a commit.

### 11. What is HEAD?
A reference to the currently checked-out commit/branch context.

### 12. What is a branch?
A movable reference for a line of development.

### 13. What is origin?
A conventional name for a remote repository.

### 14. What is clone?
Creating a local copy of a repository and its history.

### 15. What is a fork?
A server-side copy under another account or namespace.

### 16. What does push do?
Sends local commits to a remote.

### 17. What does fetch do?
Downloads remote updates without integrating them into the current branch.

### 18. What does pull do?
Fetches and integrates remote updates, usually by merge unless configured otherwise.

### 19. What is a merge conflict?
A situation where Git cannot automatically combine changes.

### 20. What is a pull request?
A platform feature to propose and review changes before integration.

### 21. What is rebase?
Replaying commits onto another base, creating new commit IDs.

### 22. Why avoid rebasing shared commits?
It rewrites history that collaborators may already depend on.

### 23. What is stash?
A temporary storage mechanism for working changes.

### 24. What is a tag?
A named reference to a specific commit, often used for releases.

### 25. Difference between reset and revert?
Reset moves a branch pointer and may alter index/worktree; revert adds a commit that reverses changes.

### 26. What does `git reflog` show?
Recent local movements of HEAD and refs.

### 27. What does `git blame` show?
The last commit that changed each line.

### 28. What is `.gitignore`?
A file of patterns for untracked paths Git should ignore.

### 29. Does `.gitignore` untrack an already tracked file?
No. Remove it from the index, e.g. `git rm --cached file`, if appropriate.

### 30. What is a remote-tracking branch?
A local reference recording the last fetched state of a remote branch.

### 31. What is a fast-forward merge?
Moving the current branch pointer forward when no divergent commit needs combining.

### 32. What does `git diff --staged` show?
Differences between the index and the current commit.

### 33. What is a detached HEAD?
HEAD points directly to a commit rather than a local branch.

### 34. How do you create and switch to a branch?
`git switch -c branch-name`.

### 35. How can you preview untracked cleanup?
`git clean -nd`.

### 36. What is GitHub Actions?
A workflow automation service for repository events such as pushes and pull requests.
