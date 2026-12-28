# How to Upload This Project to GitHub (Windows PowerShell)

[Home](README.md)

## Before you start
1. Install Git, then check: `git --version`.
2. Set your identity:
```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
3. Extract the ZIP (right-click → **Extract All**). Windows may create a folder inside a folder: use the one that directly contains `README.md`.
4. On GitHub create a new repository named `git-github-mastery`. **Do not** add a README, licence or .gitignore.

## First upload

```powershell
cd "PATH_TO_PROJECT"
git init
git add .
git commit -m "Initial commit: Git and GitHub Mastery Notes"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `PATH_TO_PROJECT` with your folder, for example `C:\Users\You\Downloads\git-github-mastery`, and `YOUR_GITHUB_REPOSITORY_URL` with the address from GitHub, for example `https://github.com/YOUR_USERNAME/git-github-mastery.git`. A browser window or credential prompt may ask you to sign in; use a token, not your password.

## Updating later

```powershell
cd "PATH_TO_PROJECT"
git pull --ff-only
git status
git add .
git commit -m "Update Git and GitHub notes"
git push
```

## If the folder is already a Git repository

Check first:
```powershell
git rev-parse --is-inside-work-tree
git rev-parse --show-toplevel
git remote -v
```
- If the first command prints `true`, do **not** run `git init` again.
- Make sure the top level is this project folder, not a parent such as your home folder.

| `git remote -v` shows | Do this |
|---|---|
| Nothing | `git remote add origin URL` |
| `origin` with the correct URL | Nothing; just push |
| `origin` with a wrong URL | `git remote set-url origin URL` |
| `origin` you want to keep, plus a new destination | `git remote add github URL`, then `git push -u github main` |

This script adds or updates `origin` without creating a duplicate:
```powershell
$url = "YOUR_GITHUB_REPOSITORY_URL"
if (git remote | Select-String -SimpleMatch -Quiet "origin") {
    git remote set-url origin $url
} else {
    git remote add origin $url
}
git remote -v
```
Run `set-url` only if you are sure you want to replace the old address.

## If the push is rejected
The GitHub repository probably already has commits, such as a README.
```powershell
git pull origin main --allow-unrelated-histories
# resolve any conflicts, then:
git add .
git commit -m "Merge remote starting files"
git push -u origin main
```
If Git merged without conflicts and already made the commit, just push. Do not force push over work you want to keep.

More help: [Common Errors](Troubleshooting/COMMON-ERRORS.md).
