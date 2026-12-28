# 100 Git Interview Questions and Answers

[Module 10](README.md) · [Home](../README.md) · [GitHub questions →](GITHUB-INTERVIEW-QUESTIONS.md)

## Basics (1–25)

1. **What is Git?** A distributed version control system.
2. **What is version control?** Recording changes so earlier versions can be reviewed or restored.
3. **Who created Git?** Linus Torvalds, in 2005.
4. **What does distributed mean?** Each clone holds the full history.
5. **What is a repository?** Project files plus the history in `.git`.
6. **What is a commit?** A snapshot with author, time, message and parent links.
7. **What is the staging area?** The proposed contents of the next commit.
8. **What is the working directory?** The checked-out files you edit.
9. **How do you start a repository?** `git init`.
10. **How do you copy an existing one?** `git clone <url>`.
11. **What does `git status` show?** Branch, staged, unstaged and untracked changes.
12. **What does `git add` do?** Stages the current content of files.
13. **`git add .` vs `git add -A`?** `.` covers the current folder and below; `-A` covers the whole working tree.
14. **What does `git commit -a` do?** Stages changes to tracked files and commits; new files are excluded.
15. **How do you see history?** `git log`.
16. **How do you see a compact graph?** `git log --oneline --graph --all`.
17. **What is HEAD?** The reference to your current position.
18. **What does `HEAD~2` mean?** Two commits back along first parents.
19. **`HEAD^` vs `HEAD^2`?** First parent vs second parent of a merge.
20. **What is a commit hash?** An identifier computed from the commit's content.
21. **What is `.gitignore`?** Patterns for untracked files Git should ignore.
22. **Are empty folders tracked?** No.
23. **Where is global configuration stored?** Usually `~/.gitconfig`.
24. **Configuration precedence?** Local overrides global, which overrides system.
25. **How do you get help?** `git help <command>` or `git <command> -h`.

## Changes and undoing (26–45)

26. **What does `git diff` show?** Unstaged changes.
27. **And `git diff --staged`?** Staged changes compared with HEAD.
28. **`main..feature` vs `main...feature` in diff?** Two dots compares the tips; three dots compares feature with the merge base.
29. **What does `git show` do?** Displays an object, usually a commit and its changes.
30. **How do you discard an unstaged edit?** `git restore <file>`.
31. **How do you unstage?** `git restore --staged <file>`.
32. **What is `git reset --soft`?** Moves the branch and keeps changes staged.
33. **`--mixed`?** Moves the branch and unstages, keeping files.
34. **`--hard`?** Moves the branch and overwrites index and files.
35. **What is `git revert`?** A new commit that undoes an earlier one.
36. **Reset or revert on a shared branch?** Revert.
37. **How do you change the last message?** `git commit --amend`.
38. **How do you add a forgotten file to the last commit?** Stage it, then `git commit --amend --no-edit`.
39. **What does `git clean` do?** Deletes untracked files.
40. **Why use `git clean -n`?** To preview deletions.
41. **`git rm` vs `git rm --cached`?** Remove from disk and index vs from index only.
42. **What does `git mv` do?** Renames and stages.
43. **Does Git record renames?** It infers them from content similarity.
44. **Can you recover uncommitted work after `reset --hard`?** Generally not; staged content may sometimes be salvaged with `git fsck --lost-found`.
45. **How do you restore one file from an old commit?** `git restore --source=<commit> -- <file>`.

## Branching and merging (46–65)

46. **What is a branch?** A movable pointer to a commit.
47. **Why are branches cheap?** Creating one only writes a reference.
48. **How do you create and switch?** `git switch -c <name>`.
49. **`switch` vs `checkout`?** `checkout` also restores files; `switch` only changes branch.
50. **What is a merge?** Combining histories.
51. **What is a fast-forward?** Moving a pointer ahead with no new commit.
52. **What is a three-way merge?** Combining two tips using their common ancestor.
53. **What is a merge base?** The best common ancestor.
54. **What does `--no-ff` do?** Forces a merge commit.
55. **What does `--squash` do in merge?** Stages the combined changes without recording a merge; you commit them yourself.
56. **When does a conflict occur?** When Git cannot combine changes automatically.
57. **How do you resolve one?** Edit, `git add`, then commit or continue.
58. **How do you cancel a merge?** `git merge --abort`.
59. **What do `ours` and `theirs` mean in a merge?** Current branch and incoming branch.
60. **And in a rebase?** `ours` is the new base; `theirs` is your commit being replayed.
61. **`branch -d` vs `-D`?** Safe delete vs forced delete.
62. **How do you list merged branches?** `git branch --merged`.
63. **What is detached HEAD?** HEAD points directly to a commit.
64. **How do you keep work made there?** `git switch -c <name>`.
65. **What is an orphan branch?** A branch with no parent history, made with `git switch --orphan`.

## Remotes (66–78)

66. **What is a remote?** A named reference to another repository.
67. **What is `origin`?** The default remote name after cloning.
68. **What is a remote-tracking branch?** A local record of a remote branch.
69. **`fetch` vs `pull`?** Download only vs download and integrate.
70. **What does `pull --rebase` do?** Replays local commits on the fetched tip.
71. **What does `pull --ff-only` do?** Updates only if a fast-forward is possible.
72. **What is an upstream branch?** The branch your branch tracks.
73. **How do you set it?** `git push -u origin <branch>`.
74. **Why is a push rejected as non-fast-forward?** The remote has commits you lack.
75. **`--force` vs `--force-with-lease`?** The latter checks the remote is where you expect.
76. **How do you delete a remote branch?** `git push origin --delete <branch>`.
77. **What does `fetch --prune` do?** Removes stale remote-tracking references.
78. **What is a bare repository?** One without a working directory, used for sharing.

## Advanced (79–100)

79. **What is rebase?** Replaying commits onto a new base.
80. **When should you avoid it?** On commits others rely on.
81. **What is interactive rebase?** Editing, reordering, squashing or dropping commits.
82. **`squash` vs `fixup`?** Both combine; `fixup` discards the message.
83. **What is cherry-pick?** Applying a specific commit's change elsewhere.
84. **What is stash?** Temporary storage of uncommitted changes.
85. **`stash pop` vs `apply`?** Pop removes the entry on success.
86. **Lightweight vs annotated tag?** A plain pointer vs an object with metadata.
87. **Are tags pushed automatically?** No.
88. **What is reflog?** A local log of reference movements.
89. **How do you recover a deleted branch?** Find the commit in reflog and create a branch there.
90. **What is bisect?** Binary search for the commit that introduced a change.
91. **What is blame?** Shows the last commit that changed each line.
92. **What are Git's object types?** Blob, tree, commit, tag.
93. **What is `git gc`?** Housekeeping that compresses and prunes objects.
94. **What are hooks?** Scripts run at events such as `pre-commit`.
95. **Are hooks cloned?** No, `.git/hooks` is not transferred.
96. **What is a submodule?** A repository pinned at a commit inside another.
97. **What is a worktree?** An extra working folder for the same repository.
98. **What is a shallow clone?** A clone with limited history, `--depth`.
99. **What is rerere?** "Reuse recorded resolution" for conflicts.
100. **How do you remove a secret from history?** Rotate it, then rewrite with `git filter-repo` and coordinate with users.
