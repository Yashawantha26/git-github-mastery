# Start Here — Your First Git Session

Welcome! You do not need prior Git knowledge. Work through this page in order.

## 1. Understand the idea
Git records changes to files over time. A repository is a project folder whose history is tracked by Git. GitHub hosts Git repositories online and adds collaboration features.

## 2. Install and verify
Install Git for your operating system using the official instructions in `01_INSTALLATION_AND_SETUP/`. Open a new VS Code terminal and run:
```bash
git --version
```
If a version is printed, Git is available in that terminal.

## 3. Set your commit identity
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```
These values label commits; they are not your GitHub password.

## 4. Create your first repository
```bash
mkdir git-first-session
cd git-first-session
git init
```
Create a file named `README.md` in VS Code and add a short project description. Then:
```bash
git status
git add README.md
git status
git commit -m "Add project README"
git log --oneline
```

## 5. Learn the core cycle
**Edit → `git status` → `git add` → `git commit`**. Editing changes the working directory; `add` stages selected changes; `commit` saves a snapshot in local history.

## 6. Move to GitHub
Create an empty repository on GitHub, then follow `04_GITHUB_REMOTE_REPOSITORIES/08_Upload_Local_Project_to_GitHub.md`. Do not initialize the GitHub repository with a README if you are following the simplest existing-local-project sequence.

## 7. Practice safely
- Run `git status` before and after important operations.
- Read command explanations before using them.
- Avoid `git reset --hard`, `git clean -fd`, and force push until you understand their effects.
- Never share personal access tokens or passwords.

## 8. Explain it in one minute
“Git is a distributed version control system. It tracks project changes in commits. I edit files in the working directory, stage selected changes with `git add`, and save them with `git commit`. GitHub hosts remote repositories so people can share code and collaborate using branches and pull requests.”
