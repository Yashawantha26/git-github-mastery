# Git Commands Cheat Sheet

[Home](../README.md) · [Cheat Sheet](COMMANDS-CHEATSHEET.md) · [Basic](BASIC-COMMANDS.md) · [Intermediate](INTERMEDIATE-COMMANDS.md) · [Advanced](ADVANCED-COMMANDS.md)

Examples marked with **Expected output** were run with Git 2.43.0. Commit hashes, dates, paths and wording can differ on your computer.

## The practice repository used in the examples

Each example starts from a fresh copy of this repository. Create it in an empty folder to follow along (macOS, Linux or Git Bash):

```bash
mkdir demo && cd demo
git init -q --bare -b main ../remote.git
git init -q -b main .
printf 'Hello\n' > app.txt; git add app.txt; git commit -qm "Add app file"
printf '*.log\n.env\n' > .gitignore; git add .gitignore; git commit -qm "Add gitignore"
printf '# Demo\n' > README.md; git add README.md; git commit -qm "Add README"
git remote add origin ../remote.git
git push -qu origin main
git switch -qc feature/login
printf 'login form\n' > login.txt; git add login.txt; git commit -qm "Add login form"
git switch -q main
```

Some examples first add an extra change, such as an edited file or a teammate's commit. Their output reflects that starting point.

## Index

**Basic:** [`git --version`](#1-git---version) · [`git config`](#2-git-config) · [`git help`](#3-git-help) · [`git init`](#4-git-init) · [`git clone`](#5-git-clone) · [`git status`](#6-git-status) · [`git add`](#7-git-add) · [`git commit`](#8-git-commit) · [`git log`](#9-git-log) · [`git diff`](#10-git-diff) · [`git show`](#11-git-show) · [`git rm`](#12-git-rm) · [`git mv`](#13-git-mv) · [`git restore`](#14-git-restore) · [`git restore --staged`](#15-git-restore---staged) · [`git check-ignore`](#16-git-check-ignore) · [`git remote`](#17-git-remote) · [`git push`](#18-git-push) · [`git pull`](#19-git-pull) · [`git branch`](#20-git-branch) · [`git switch`](#21-git-switch) · [`git merge`](#22-git-merge)

**Intermediate:** [`git checkout`](#23-git-checkout) · [`git branch -d`](#24-git-branch--d) · [`git merge --no-ff`](#25-git-merge---no-ff) · [`git merge --abort`](#26-git-merge---abort) · [`git fetch`](#27-git-fetch) · [`git push -u`](#28-git-push--u) · [`git remote set-url`](#29-git-remote-set-url) · [`git tag`](#30-git-tag) · [`git push <tag>`](#31-git-push-tag) · [`git stash`](#32-git-stash) · [`git stash pop`](#33-git-stash-pop) · [`git commit --amend`](#34-git-commit---amend) · [`git revert`](#35-git-revert) · [`git reset --soft`](#36-git-reset---soft) · [`git reset --mixed`](#37-git-reset---mixed) · [`git reset --hard`](#38-git-reset---hard) · [`git clean`](#39-git-clean) · [`git blame`](#40-git-blame) · [`git shortlog`](#41-git-shortlog) · [`ssh-keygen`](#42-ssh-keygen) · [`ssh -T git@github.com`](#43-ssh--t-gitgithubcom)

**Advanced:** [`git rebase`](#44-git-rebase) · [`git rebase -i`](#45-git-rebase--i) · [`git commit --fixup + autosquash`](#46-git-commit---fixup--autosquash) · [`git rebase --continue / --abort`](#47-git-rebase---continue----abort) · [`git cherry-pick`](#48-git-cherry-pick) · [`git reflog`](#49-git-reflog) · [`git branch <name> <commit>`](#50-git-branch-name-commit) · [`git bisect`](#51-git-bisect) · [`git push --force-with-lease`](#52-git-push---force-with-lease) · [`git switch --detach`](#53-git-switch---detach) · [`git restore --source`](#54-git-restore---source) · [`git log -S`](#55-git-log--s) · [`git grep`](#56-git-grep) · [`git worktree`](#57-git-worktree) · [`git config alias`](#58-git-config-alias) · [`git config rerere.enabled`](#59-git-config-rerereenabled) · [`git fsck`](#60-git-fsck) · [`git filter-repo`](#61-git-filter-repo)

## Basic commands

### 1. git --version

**Command:** `git --version`

**Purpose:** Check that Git is installed

**Syntax:**

```text
git --version
```

**Explanation:** Prints the installed version.

**Practical example:**

```bash
git --version
```

**Expected output:**

```text
git version 2.43.0
```

**When to use it:** After installing, or before reporting a bug.

**Common mistake:** Typing `git -version` with one dash.

### 2. git config

**Command:** `git config`

**Purpose:** Set your identity and preferences

**Syntax:**

```text
git config [--global|--local] <key> <value>
```

**Explanation:** `--global` applies to every repository of your user; `--local` (default) only to this one. Local wins over global.

**Practical example:**

```bash
git config user.name "Asha Rao"
git config user.email "asha@example.com"
git config --get user.name
```

**Expected output:**

```text
Asha Rao
```

**When to use it:** Once on a new computer, or per repository for a work email.

**Common mistake:** Using an email that is not added to your GitHub account, so commits are not linked to your profile.

### 3. git help

**Command:** `git help`

**Purpose:** Read the manual for a command

**Syntax:**

```text
git help <command>  |  git <command> -h
```

**Explanation:** `-h` prints a short option list in the terminal; `git help` opens the full manual.

**Practical example:**

```bash
git rm -h || true
```

**Expected output:**

```text
usage: git rm [-f | --force] [-n] [-r] [--cached] [--ignore-unmatch]
              [--quiet] [--pathspec-from-file=<file> [--pathspec-file-nul]]
              [--] [<pathspec>...]

    -n, --[no-]dry-run    dry run
    -q, --[no-]quiet      do not list removed files
    --[no-]cached         only remove from the index
    -f, --[no-]force      override the up-to-date check
    -r                    allow recursive removal
    --[no-]ignore-unmatch exit with a zero status even if nothing matched
    --[no-]sparse         allow updating entries outside of the sparse-checkout cone
    --[no-]pathspec-from-file <file>
                          read pathspec from file
    --[no-]pathspec-file-nul
                          with --pathspec-from-file, pathspec elements are separated with NUL character
```

**When to use it:** Whenever you forget an option.

**Common mistake:** Searching the web first and copying a destructive command without reading what it does.

### 4. git init

**Command:** `git init`

**Purpose:** Create a new repository

**Syntax:**

```text
git init [-b <branch>] [<folder>]
```

**Explanation:** Creates the hidden `.git` folder that stores history.

**Practical example:**

```bash
git init -b main my-project
```

**Expected output:**

```text
Initialized empty Git repository in /home/asha/demo/my-project/.git/
```

**When to use it:** Starting to track a project that is not yet a repository.

**Common mistake:** Running it in your home folder, which makes Git track everything you own.

### 5. git clone

**Command:** `git clone`

**Purpose:** Copy an existing repository

**Syntax:**

```text
git clone <url> [<folder>]
```

**Explanation:** Downloads files and full history, and names the source `origin`.

**Practical example:**

```bash
git clone ../remote.git my-copy
```

**Expected output:**

```text
Cloning into 'my-copy'...
done.
```

**When to use it:** Joining an existing project.

**Common mistake:** Running `git init` inside the clone afterwards. It is already a repository.

### 6. git status

**Command:** `git status`

**Purpose:** Show what changed

**Syntax:**

```text
git status [-s]
```

**Explanation:** Lists staged, unstaged and untracked files and the current branch.

**Practical example:**

```bash
git status
```

**Expected output:**

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   app.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	todo.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

**When to use it:** Before and after almost every other command.

**Common mistake:** Ignoring the hints in the output. Git usually tells you the next command.

### 7. git add

**Command:** `git add`

**Purpose:** Stage changes for the next commit

**Syntax:**

```text
git add <path>... | git add . | git add -p
```

**Explanation:** Copies the current content of a file into the staging area. `-p` lets you pick hunks.

**Practical example:**

```bash
git add app.txt
git status -s
```

**Expected output:**

```text
M  app.txt
```

**When to use it:** When a change is ready to be recorded.

**Common mistake:** Editing a file after `git add` and expecting the later edit to be committed.

### 8. git commit

**Command:** `git commit`

**Purpose:** Record a snapshot

**Syntax:**

```text
git commit -m "<message>"
```

**Explanation:** Saves everything staged as a new commit with a message, author and time.

**Practical example:**

```bash
git commit -m "Add Git line to app"
```

**Expected output:**

```text
[main e2a1edc] Add Git line to app
 1 file changed, 1 insertion(+)
```

**When to use it:** After each small, complete change.

**Common mistake:** Messages such as "update" or "fix" that explain nothing.

### 9. git log

**Command:** `git log`

**Purpose:** View history

**Syntax:**

```text
git log [--oneline] [--graph] [--all] [-n <count>]
```

**Explanation:** Lists commits, newest first. Press `q` to leave the pager.

**Practical example:**

```bash
git log --oneline --graph --all
```

**Expected output:**

```text
* 0fc1b16 Add login form
* 3f8ddc3 Add README
* 7f59a82 Add gitignore
* fdc385f Add app file
```

**When to use it:** To find a commit or understand what happened.

**Common mistake:** Thinking a commit is lost when it is only on another branch. Add `--all`.

### 10. git diff

**Command:** `git diff`

**Purpose:** Compare changes

**Syntax:**

```text
git diff [--staged] [<commit>] [<commit>] [-- <path>]
```

**Explanation:** Plain `git diff` shows unstaged changes; `--staged` shows what will be committed.

**Practical example:**

```bash
git diff
```

**Expected output:**

```text
diff --git a/app.txt b/app.txt
index e965047..05d033b 100644
--- a/app.txt
+++ b/app.txt
@@ -1 +1,2 @@
 Hello
+Git
```

**When to use it:** Reviewing your work before staging or committing.

**Common mistake:** Seeing empty output after `git add` and assuming the change vanished. Use `--staged`.

### 11. git show

**Command:** `git show`

**Purpose:** Inspect one commit

**Syntax:**

```text
git show <commit> [--stat]
```

**Explanation:** Shows the message and changes of a commit, tag or file version.

**Practical example:**

```bash
git show --stat HEAD
```

**Expected output:**

```text
commit 3f8ddc379c7c95bc0ec1ad8c2b14b7125bd1a531
Author: Asha Rao <asha@example.com>
Date:   Thu Jan 15 10:00:00 2026 +0530

    Add README

 README.md | 1 +
 1 file changed, 1 insertion(+)
```

**When to use it:** To check exactly what a commit contains.

**Common mistake:** Confusing `HEAD~1` (the parent) with `HEAD` (the current commit).

### 12. git rm

**Command:** `git rm`

**Purpose:** Delete a tracked file

**Syntax:**

```text
git rm <file> | git rm --cached <file>
```

**Explanation:** Removes the file and stages the removal. `--cached` stops tracking but keeps the file on disk.

**Practical example:**

```bash
git rm --cached README.md
git status -s
```

**Expected output:**

```text
rm 'README.md'
D  README.md
?? README.md
```

**When to use it:** Removing files, or un-tracking a file that should be ignored.

**Common mistake:** Forgetting `--cached` and deleting your only local copy of a config file.

### 13. git mv

**Command:** `git mv`

**Purpose:** Rename or move a tracked file

**Syntax:**

```text
git mv <old> <new>
```

**Explanation:** Renames the file and stages the rename in one step.

**Practical example:**

```bash
git mv app.txt main.txt
git status -s
```

**Expected output:**

```text
R  app.txt -> main.txt
```

**When to use it:** Reorganising a project.

**Common mistake:** Renaming only letter case on Windows or macOS with a normal rename. Use `git mv`.

### 14. git restore

**Command:** `git restore`

**Purpose:** Discard changes in the working directory

**Syntax:**

```text
git restore <file>
```

**Explanation:** Replaces the file with the staged (or last committed) version.

**Practical example:**

```bash
git restore app.txt
cat app.txt
```

**Expected output:**

```text
Hello
```

**When to use it:** Throwing away an edit you do not want.

**Common mistake:** Using it on work you still need. Uncommitted changes cannot be recovered by Git.

### 15. git restore --staged

**Command:** `git restore --staged`

**Purpose:** Unstage a file

**Syntax:**

```text
git restore --staged <file>
```

**Explanation:** Takes the file out of the staging area; your edit stays.

**Practical example:**

```bash
git restore --staged app.txt
git status -s
```

**Expected output:**

```text
 M app.txt
```

**When to use it:** You staged a file by mistake.

**Common mistake:** Leaving out `--staged`, which discards edits instead.

### 16. git check-ignore

**Command:** `git check-ignore`

**Purpose:** Explain why a file is ignored

**Syntax:**

```text
git check-ignore -v <path>
```

**Explanation:** Shows which `.gitignore` line matches.

**Practical example:**

```bash
git check-ignore -v debug.log
```

**Expected output:**

```text
.gitignore:1:*.log	debug.log
```

**When to use it:** A file does not appear in `git status`.

**Common mistake:** Adding a tracked file to `.gitignore` and expecting Git to stop tracking it.

### 17. git remote

**Command:** `git remote`

**Purpose:** Manage links to other repositories

**Syntax:**

```text
git remote -v | add <name> <url> | remove <name>
```

**Explanation:** A remote is a saved name for a repository URL.

**Practical example:**

```bash
git remote -v
```

**Expected output:**

```text
origin	../remote.git (fetch)
origin	../remote.git (push)
```

**When to use it:** Connecting a local project to GitHub.

**Common mistake:** Adding `origin` twice. Use `git remote set-url origin <url>` to change it.

### 18. git push

**Command:** `git push`

**Purpose:** Upload commits

**Syntax:**

```text
git push [<remote> <branch>]
```

**Explanation:** Sends your commits to the remote branch.

**Practical example:**

```bash
git push
```

**Expected output:**

```text
To ../remote.git
   3f8ddc3..4c84598  main -> main
```

**When to use it:** Sharing or backing up committed work.

**Common mistake:** Pushing before committing: uncommitted work is never uploaded.

### 19. git pull

**Command:** `git pull`

**Purpose:** Download and integrate commits

**Syntax:**

```text
git pull [--rebase|--ff-only]
```

**Explanation:** A fetch followed by a merge or rebase. `--ff-only` refuses to create a merge commit.

**Practical example:**

```bash
git pull --ff-only
```

**Expected output:**

```text
From ../remote
   3f8ddc3..ac44cb0  main       -> origin/main
Updating 3f8ddc3..ac44cb0
Fast-forward
 team.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 team.txt
```

**When to use it:** Before starting work and before pushing.

**Common mistake:** Pulling with uncommitted edits to the same files.

### 20. git branch

**Command:** `git branch`

**Purpose:** List or create branches

**Syntax:**

```text
git branch [<name>] [-a] [-vv]
```

**Explanation:** A branch is a movable pointer to a commit. Creating one does not switch to it.

**Practical example:**

```bash
git branch bugfix/typo
git branch
```

**Expected output:**

```text
  bugfix/typo
  feature/login
* main
```

**When to use it:** To start a separate line of work or see what exists.

**Common mistake:** Creating a branch and committing without switching to it.

### 21. git switch

**Command:** `git switch`

**Purpose:** Change branch

**Syntax:**

```text
git switch <branch> | git switch -c <new-branch>
```

**Explanation:** `-c` creates the branch and switches to it.

**Practical example:**

```bash
git switch -c feature/search
```

**Expected output:**

```text
Switched to a new branch 'feature/search'
```

**When to use it:** Moving between tasks.

**Common mistake:** Switching with half-finished edits without committing or stashing them.

### 22. git merge

**Command:** `git merge`

**Purpose:** Combine branches

**Syntax:**

```text
git merge <branch>
```

**Explanation:** Brings the other branch's commits into the branch you are on.

**Practical example:**

```bash
git merge feature/login
```

**Expected output:**

```text
Updating 3f8ddc3..0fc1b16
Fast-forward
 login.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
```

**When to use it:** A feature is finished and reviewed.

**Common mistake:** Being on the wrong branch. Merge *into* the current branch.

## Intermediate commands

### 23. git checkout

**Command:** `git checkout`

**Purpose:** Older command to switch branches or restore files

**Syntax:**

```text
git checkout <branch> | -b <new> | -- <file>
```

**Explanation:** Still works everywhere. `switch` and `restore` split its two jobs into clearer commands.

**Practical example:**

```bash
git checkout -b hotfix/banner
```

**Expected output:**

```text
Switched to a new branch 'hotfix/banner'
```

**When to use it:** Following older tutorials or scripts.

**Common mistake:** `git checkout <file>` silently discards edits.

### 24. git branch -d

**Command:** `git branch -d`

**Purpose:** Delete a branch

**Syntax:**

```text
git branch -d <name> | -D <name>
```

**Explanation:** `-d` deletes only merged branches; `-D` forces deletion.

**Practical example:**

```bash
git merge -q feature/login
git branch -d feature/login
```

**Expected output:**

```text
Deleted branch feature/login (was 0fc1b16).
```

**When to use it:** Cleaning up after a merge.

**Common mistake:** Using `-D` by habit and losing unmerged work.

### 25. git merge --no-ff

**Command:** `git merge --no-ff`

**Purpose:** Always create a merge commit

**Syntax:**

```text
git merge --no-ff <branch>
```

**Explanation:** Keeps a visible record that a feature branch existed.

**Practical example:**

```bash
git merge --no-ff feature/login -m "Merge feature/login"
git log --oneline --graph -n 3
```

**Expected output:**

```text
Merge made by the 'ort' strategy.
 login.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
*   f252c42 Merge feature/login
|\  
| * 0fc1b16 Add login form
|/  
* 3f8ddc3 Add README
```

**When to use it:** Git Flow, or teams that want one merge commit per feature.

**Common mistake:** Using it for tiny syncs, which fills history with noise.

### 26. git merge --abort

**Command:** `git merge --abort`

**Purpose:** Cancel a conflicted merge

**Syntax:**

```text
git merge --abort
```

**Explanation:** Returns to the state before the merge started.

**Practical example:**

```bash
git merge feature/login || true
git merge --abort
git status
```

**Expected output:**

```text
Auto-merging login.txt
CONFLICT (add/add): Merge conflict in login.txt
Automatic merge failed; fix conflicts and then commit the result.
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

**When to use it:** A conflict you are not ready to resolve.

**Common mistake:** Starting a merge with uncommitted changes, which abort may not be able to restore.

### 27. git fetch

**Command:** `git fetch`

**Purpose:** Download without changing your files

**Syntax:**

```text
git fetch [<remote>] [--prune]
```

**Explanation:** Updates remote-tracking branches such as `origin/main`. `--prune` drops deleted ones.

**Practical example:**

```bash
git fetch
git log --oneline main..origin/main
```

**Expected output:**

```text
From ../remote
   3f8ddc3..ac44cb0  main       -> origin/main
ac44cb0 Add team file
```

**When to use it:** To review incoming work before integrating it.

**Common mistake:** Expecting your files to change after a fetch.

### 28. git push -u

**Command:** `git push -u`

**Purpose:** Push a new branch and set its upstream

**Syntax:**

```text
git push -u origin <branch>
```

**Explanation:** After `-u`, plain `git push` and `git pull` work on that branch.

**Practical example:**

```bash
git switch -q feature/login
git push -u origin feature/login
```

**Expected output:**

```text
To ../remote.git
 * [new branch]      feature/login -> feature/login
branch 'feature/login' set up to track 'origin/feature/login'.
```

**When to use it:** The first push of every new branch.

**Common mistake:** Misspelling the branch name and creating a second remote branch.

### 29. git remote set-url

**Command:** `git remote set-url`

**Purpose:** Change a remote's address

**Syntax:**

```text
git remote set-url <name> <url>
```

**Explanation:** Replaces the URL without removing the remote.

**Practical example:**

```bash
git remote set-url origin git@github.com:USER/REPO.git
git remote -v
```

**Expected output:**

```text
origin	https://github.com/USER/REPO.git (fetch)
origin	https://github.com/USER/REPO.git (push)
```

**When to use it:** Switching HTTPS to SSH, or after a repository is renamed.

**Common mistake:** Running `git remote add` again and getting `remote origin already exists`.

### 30. git tag

**Command:** `git tag`

**Purpose:** Mark a release

**Syntax:**

```text
git tag [-a <name> -m "<msg>"]
```

**Explanation:** Annotated tags (`-a`) store author, date and message.

**Practical example:**

```bash
git tag -a v1.0.0 -m "First release"
git tag -n
```

**Expected output:**

```text
v1.0.0          First release
```

**When to use it:** Marking versions you ship.

**Common mistake:** Expecting `git push` to send tags. Push them explicitly.

### 31. git push <tag>

**Command:** `git push <tag>`

**Purpose:** Publish a tag

**Syntax:**

```text
git push origin <tag> | git push --follow-tags
```

**Explanation:** Uploads the tag so others and GitHub Releases can use it.

**Practical example:**

```bash
git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
```

**Expected output:**

```text
To ../remote.git
 * [new tag]         v1.0.0 -> v1.0.0
```

**When to use it:** Right after creating a release tag.

**Common mistake:** Moving a tag that others have already fetched.

### 32. git stash

**Command:** `git stash`

**Purpose:** Put unfinished work aside

**Syntax:**

```text
git stash push [-u] [-m "<msg>"]
```

**Explanation:** Saves uncommitted changes and cleans the working directory. `-u` includes untracked files.

**Practical example:**

```bash
git stash push -m "half-done greeting"
git stash list
```

**Expected output:**

```text
Saved working directory and index state On main: half-done greeting
stash@{0}: On main: half-done greeting
```

**When to use it:** You must switch tasks urgently.

**Common mistake:** Forgetting untracked files need `-u`.

### 33. git stash pop

**Command:** `git stash pop`

**Purpose:** Bring stashed work back

**Syntax:**

```text
git stash pop | apply [stash@{n}]
```

**Explanation:** `pop` applies and removes the entry; `apply` keeps it.

**Practical example:**

```bash
git stash pop
```

**Expected output:**

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   app.txt

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (716526c3af2e26a465bdb3c8d646f7ed14b25616)
```

**When to use it:** Returning to unfinished work.

**Common mistake:** Running `git stash drop` or `clear` on work you still need.

### 34. git commit --amend

**Command:** `git commit --amend`

**Purpose:** Fix the latest commit

**Syntax:**

```text
git commit --amend [-m <msg>] [--no-edit]
```

**Explanation:** Replaces the last commit with a new one.

**Practical example:**

```bash
git commit --amend -m "Add README with project title"
git log --oneline -n 2
```

**Expected output:**

```text
[main e7231ca] Add README with project title
 Date: Thu Jan 15 10:00:00 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
e7231ca Add README with project title
7f59a82 Add gitignore
```

**When to use it:** A typo in the message or a forgotten file, before pushing.

**Common mistake:** Amending a commit that others already pulled.

### 35. git revert

**Command:** `git revert`

**Purpose:** Undo a commit safely

**Syntax:**

```text
git revert <commit>
```

**Explanation:** Adds a new commit that reverses an old one. History is not rewritten.

**Practical example:**

```bash
git revert --no-edit HEAD
```

**Expected output:**

```text
[main b2a0392] Revert "Add README"
 Date: Thu Jan 15 10:00:00 2026 +0530
 1 file changed, 1 deletion(-)
 delete mode 100644 README.md
```

**When to use it:** Undoing something already pushed.

**Common mistake:** Reverting a merge commit without `-m 1`.

### 36. git reset --soft

**Command:** `git reset --soft`

**Purpose:** Undo commits, keep changes staged

**Syntax:**

```text
git reset --soft <commit>
```

**Explanation:** Moves the branch only.

**Practical example:**

```bash
git reset --soft HEAD~1
git status -s
```

**Expected output:**

```text
A  README.md
```

**When to use it:** Re-doing the last commit or combining commits.

**Common mistake:** Using it on pushed commits and then force pushing over teammates.

### 37. git reset --mixed

**Command:** `git reset --mixed`

**Purpose:** Undo commits, keep changes unstaged

**Syntax:**

```text
git reset [--mixed] <commit>
```

**Explanation:** The default mode: moves the branch and resets the staging area.

**Practical example:**

```bash
git reset HEAD~1
git status -s
```

**Expected output:**

```text
?? README.md
```

**When to use it:** Splitting one commit into several.

**Common mistake:** Thinking the files were deleted. They are now untracked or modified.

### 38. git reset --hard

**Command:** `git reset --hard`

**Purpose:** Discard commits and changes

**Syntax:**

```text
git reset --hard <commit>
```

**Explanation:** Moves the branch and overwrites staging area and working directory.

**Practical example:**

```bash
git reset --hard HEAD~1
git status -s
```

**Expected output:**

```text
HEAD is now at 7f59a82 Add gitignore
```

**When to use it:** Throwing away local work on purpose.

**Common mistake:** Running it with uncommitted work, which is permanently lost.

### 39. git clean

**Command:** `git clean`

**Purpose:** Delete untracked files

**Syntax:**

```text
git clean -n | -f [-d] [-x]
```

**Explanation:** `-n` previews, `-f` deletes, `-d` includes folders, `-x` also deletes ignored files.

**Practical example:**

```bash
git clean -n
git clean -f
git status -s
```

**Expected output:**

```text
Would remove junk.tmp
Removing junk.tmp
```

**When to use it:** Removing build leftovers.

**Common mistake:** Skipping `-n`, or using `-x` and deleting your `.env`.

### 40. git blame

**Command:** `git blame`

**Purpose:** See who last changed each line

**Syntax:**

```text
git blame [-L <start>,<end>] <file>
```

**Explanation:** Shows commit, author and date per line.

**Practical example:**

```bash
git blame app.txt
```

**Expected output:**

```text
^fdc385f (Asha Rao 2026-01-15 10:00:00 +0530 1) Hello
```

**When to use it:** Finding the commit that explains a line.

**Common mistake:** Using it to accuse people instead of finding context.

### 41. git shortlog

**Command:** `git shortlog`

**Purpose:** Summarise commits by author

**Syntax:**

```text
git shortlog -sn [<range>]
```

**Explanation:** Counts commits per person.

**Practical example:**

```bash
git shortlog -sn HEAD
```

**Expected output:**

```text
     3	Asha Rao
```

**When to use it:** Release notes and contribution overviews.

**Common mistake:** Omitting `HEAD` in scripts, where it then waits for input.

### 42. ssh-keygen

**Command:** `ssh-keygen`

**Purpose:** Create an SSH key pair

**Syntax:**

```text
ssh-keygen -t ed25519 -C "<email>"
```

**Explanation:** Creates a private key and a `.pub` public key. Only the public key goes to GitHub.

**Practical example:**

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

**Expected output:** Interactive, needs a network account or an extra tool, so it was not captured here.

**When to use it:** Setting up SSH on a new machine.

**Common mistake:** Pasting the private key (the file without `.pub`) anywhere.

### 43. ssh -T git@github.com

**Command:** `ssh -T git@github.com`

**Purpose:** Test SSH login to GitHub

**Syntax:**

```text
ssh -T git@github.com
```

**Explanation:** A successful login greets you by username. GitHub gives no shell access.

**Practical example:**

```bash
ssh -T git@github.com
```

**Expected output:** Interactive, needs a network account or an extra tool, so it was not captured here.

**When to use it:** After adding your public key.

**Common mistake:** Accepting an unknown host fingerprint without comparing it with GitHub's published ones.

## Advanced commands

### 44. git rebase

**Command:** `git rebase`

**Purpose:** Replay commits on a new base

**Syntax:**

```text
git rebase <base>
```

**Explanation:** Rewrites your branch's commits on top of another, giving a straight history.

**Practical example:**

```bash
git switch -q feature/login
git rebase main
git log --oneline -n 3
```

**Expected output:**

```text
Rebasing (1/1)

[KSuccessfully rebased and updated refs/heads/feature/login.
a8a071a Add login form
4c84598 Add notes
3f8ddc3 Add README
```

**When to use it:** Updating a private feature branch before a pull request.

**Common mistake:** Rebasing a shared branch.

### 45. git rebase -i

**Command:** `git rebase -i`

**Purpose:** Edit, reorder or squash commits

**Syntax:**

```text
git rebase -i <base>
```

**Explanation:** Opens a to-do list: `pick`, `reword`, `edit`, `squash`, `fixup`, `drop`.

**Practical example:**

```bash
git rebase -i HEAD~3
```

**Expected output:** Interactive, needs a network account or an extra tool, so it was not captured here.

**When to use it:** Tidying commits before review.

**Common mistake:** Deleting a line by accident, which drops that commit.

### 46. git commit --fixup + autosquash

**Command:** `git commit --fixup + autosquash`

**Purpose:** Squash a fix into an earlier commit

**Syntax:**

```text
git commit --fixup <commit>; git rebase -i --autosquash <base>
```

**Explanation:** Git places the fixup next to its target and marks it for squashing. Here the editor is skipped with `GIT_SEQUENCE_EDITOR=true`.

**Practical example:**

```bash
git commit --fixup HEAD~1
GIT_SEQUENCE_EDITOR=true git rebase -q -i --autosquash HEAD~3
git log --oneline
```

**Expected output:**

```text
[main 72d6248] fixup! Add gitignore
 1 file changed, 1 insertion(+)
b768c43 Add README
c8d3991 Add gitignore
fdc385f Add app file
```

**When to use it:** Review feedback on an earlier commit.

**Common mistake:** Force pushing the result to a branch others work on.

### 47. git rebase --continue / --abort

**Command:** `git rebase --continue / --abort`

**Purpose:** Finish or cancel a stopped rebase

**Syntax:**

```text
git rebase --continue | --abort | --skip
```

**Explanation:** After fixing a conflict, `git add` the file and continue.

**Practical example:**

```bash
git rebase main feature/login || true
git rebase --abort
git status
```

**Expected output:**

```text
Rebasing (1/1)
Auto-merging login.txt
CONFLICT (add/add): Merge conflict in login.txt
error: could not apply 0fc1b16... Add login form
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply 0fc1b16... Add login form
On branch feature/login
nothing to commit, working tree clean
```

**When to use it:** A rebase stopped on a conflict.

**Common mistake:** Running `git commit` instead of `--continue`.

### 48. git cherry-pick

**Command:** `git cherry-pick`

**Purpose:** Copy one commit to this branch

**Syntax:**

```text
git cherry-pick <commit> [-x]
```

**Explanation:** Applies that commit's change as a new commit. `-x` records the source.

**Practical example:**

```bash
git cherry-pick feature/login
```

**Expected output:**

```text
[main 0fc1b16] Add login form
 Date: Thu Jan 15 10:00:00 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
```

**When to use it:** Moving a single bug fix to a release branch.

**Common mistake:** Cherry-picking many commits where a merge is the right tool.

### 49. git reflog

**Command:** `git reflog`

**Purpose:** See where HEAD has been

**Syntax:**

```text
git reflog [<branch>]
```

**Explanation:** A local diary of HEAD movements, including commits no branch points to.

**Practical example:**

```bash
git reset -q --hard HEAD~1
git reflog -n 3
```

**Expected output:**

```text
7f59a82 HEAD@{0}: reset: moving to HEAD~1
3f8ddc3 HEAD@{1}: checkout: moving from feature/login to main
0fc1b16 HEAD@{2}: commit: Add login form
```

**When to use it:** Recovering after a bad reset or rebase.

**Common mistake:** Waiting too long: unreachable entries expire.

### 50. git branch <name> <commit>

**Command:** `git branch <name> <commit>`

**Purpose:** Recover a lost commit

**Syntax:**

```text
git branch <new-name> <commit>
```

**Explanation:** Gives an unreachable commit a name so it is kept.

**Practical example:**

```bash
git reset -q --hard HEAD~1
git branch rescue 'HEAD@{1}'
git log --oneline rescue -n 1
```

**Expected output:**

```text
3f8ddc3 Add README
```

**When to use it:** After finding the commit in the reflog.

**Common mistake:** Using `git reset --hard` again without first making the rescue branch.

### 51. git bisect

**Command:** `git bisect`

**Purpose:** Find the commit that introduced a bug

**Syntax:**

```text
git bisect start; git bisect bad; git bisect good <commit>
```

**Explanation:** Binary search through history. `git bisect run <script>` automates it.

**Practical example:**

```bash
git bisect start HEAD HEAD~2
git bisect run test -f .gitignore
git bisect reset
```

**Expected output:**

```text
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[7f59a827e797522408ef1d25cad28f7b8ad4cc5a] Add gitignore
running 'test' '-f' '.gitignore'
3f8ddc379c7c95bc0ec1ad8c2b14b7125bd1a531 is the first bad commit
commit 3f8ddc379c7c95bc0ec1ad8c2b14b7125bd1a531
Author: Asha Rao <asha@example.com>
Date:   Thu Jan 15 10:00:00 2026 +0530

    Add README

 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
bisect found first bad commit
Previous HEAD position was 7f59a82 Add gitignore
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```

**When to use it:** Something used to work and you do not know when it broke.

**Common mistake:** Forgetting `git bisect reset` and staying on an old commit.

### 52. git push --force-with-lease

**Command:** `git push --force-with-lease`

**Purpose:** Overwrite a remote branch with a safety check

**Syntax:**

```text
git push --force-with-lease
```

**Explanation:** Refuses if the remote moved since your last fetch.

**Practical example:**

```bash
git commit -q --amend -m "Add README (edited)"
git push --force-with-lease
```

**Expected output:**

```text
To ../remote.git
 + 3f8ddc3...f8274d8 main -> main (forced update)
```

**When to use it:** After rebasing your own pull request branch.

**Common mistake:** Using plain `--force` on a shared branch.

### 53. git switch --detach

**Command:** `git switch --detach`

**Purpose:** Look at an old commit

**Syntax:**

```text
git switch --detach <commit|tag>
```

**Explanation:** HEAD points at a commit, not a branch.

**Practical example:**

```bash
git switch --detach HEAD~1
git status
```

**Expected output:**

```text
HEAD is now at 7f59a82 Add gitignore
HEAD detached at 7f59a82
nothing to commit, working tree clean
```

**When to use it:** Testing an old release.

**Common mistake:** Committing here and switching away without creating a branch.

### 54. git restore --source

**Command:** `git restore --source`

**Purpose:** Take a file from another commit

**Syntax:**

```text
git restore --source=<commit> -- <file>
```

**Explanation:** Restores one file without moving any branch.

**Practical example:**

```bash
git restore --source=feature/login -- login.txt
git status -s
```

**Expected output:**

```text
?? login.txt
```

**When to use it:** Recovering a single deleted or older file.

**Common mistake:** Overwriting uncommitted edits in that file.

### 55. git log -S

**Command:** `git log -S`

**Purpose:** Find when a string was added or removed

**Syntax:**

```text
git log -S "<text>" [--oneline]
```

**Explanation:** The 'pickaxe' search over history.

**Practical example:**

```bash
git log -S "Hello" --oneline
```

**Expected output:**

```text
fdc385f Add app file
```

**When to use it:** Tracing a function, setting or leaked secret.

**Common mistake:** Using `--grep`, which searches messages only.

### 56. git grep

**Command:** `git grep`

**Purpose:** Search tracked files

**Syntax:**

```text
git grep -n <pattern>
```

**Explanation:** Fast search that skips untracked and ignored files.

**Practical example:**

```bash
git grep -n Hello
```

**Expected output:**

```text
app.txt:1:Hello
```

**When to use it:** Finding usages in a project.

**Common mistake:** Expecting it to search files you have not added.

### 57. git worktree

**Command:** `git worktree`

**Purpose:** Check out a second branch in another folder

**Syntax:**

```text
git worktree add <path> <branch>
```

**Explanation:** One repository, several working folders.

**Practical example:**

```bash
git worktree add ../login-tree feature/login
git worktree list
```

**Expected output:**

```text
Preparing worktree (checking out 'feature/login')
HEAD is now at 0fc1b16 Add login form
/home/asha/demo        3f8ddc3 [main]
/home/asha/login-tree  0fc1b16 [feature/login]
```

**When to use it:** Fixing a hotfix without disturbing current work.

**Common mistake:** Deleting the folder by hand and leaving a stale entry. Use `git worktree remove`.

### 58. git config alias

**Command:** `git config alias`

**Purpose:** Create shortcuts

**Syntax:**

```text
git config --global alias.<name> "<command>"
```

**Explanation:** Defines your own command names.

**Practical example:**

```bash
git config alias.lg "log --oneline --graph --all"
git lg
```

**Expected output:**

```text
* 0fc1b16 Add login form
* 3f8ddc3 Add README
* 7f59a82 Add gitignore
* fdc385f Add app file
```

**When to use it:** Commands you type often.

**Common mistake:** Hiding destructive commands behind short names.

### 59. git config rerere.enabled

**Command:** `git config rerere.enabled`

**Purpose:** Reuse recorded conflict resolutions

**Syntax:**

```text
git config --global rerere.enabled true
```

**Explanation:** Git remembers how you solved a conflict and replays it.

**Practical example:**

```bash
git config rerere.enabled true
git config --get rerere.enabled
```

**Expected output:**

```text
true
```

**When to use it:** Long-lived branches that conflict repeatedly.

**Common mistake:** Not reviewing the automatically applied resolution.

### 60. git fsck

**Command:** `git fsck`

**Purpose:** Check repository integrity

**Syntax:**

```text
git fsck [--lost-found]
```

**Explanation:** Verifies objects and can list dangling ones.

**Practical example:**

```bash
git fsck && echo 'fsck finished'
```

**Expected output:**

```text
fsck finished
```

**When to use it:** Suspected corruption or deep recovery.

**Common mistake:** Treating 'dangling' objects as errors. They are normal.

### 61. git filter-repo

**Command:** `git filter-repo`

**Purpose:** Remove data from all history

**Syntax:**

```text
git filter-repo --invert-paths --path <file>
```

**Explanation:** A separate tool recommended by the Git project over `filter-branch`. It rewrites every affected commit.

**Practical example:**

```bash
git filter-repo --invert-paths --path .env
```

**Expected output:** Interactive, needs a network account or an extra tool, so it was not captured here.

**When to use it:** Purging a secret or huge file. Rotate the secret first.

**Common mistake:** Believing this removes copies in forks and other people's clones.
