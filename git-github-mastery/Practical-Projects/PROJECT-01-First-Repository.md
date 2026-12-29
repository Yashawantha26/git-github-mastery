# Project 01: Create and Push a First Repository

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-02-Update-Repository.md)

## Objective
Put a local project on GitHub.

## Requirements
- Git installed and configured
- A GitHub account with HTTPS or SSH authentication

## Step-by-step instructions and commands

### Step 1: Create the project

```bash
mkdir first-repo
cd first-repo
git init -b main
echo "# First Repo" > README.md
```

### Step 2: Commit

```bash
git status
git add README.md
git commit -m "Add README"
```

### Step 3: Create an empty repository on GitHub

Select **+ → New repository**, name it `first-repo`, and leave README, licence and .gitignore unticked.

### Step 4: Connect and push

```bash
git remote add origin https://github.com/YOUR_USERNAME/first-repo.git
git push -u origin main
```

## Expected results
- The repository page shows `README.md`.
- `git status` says your branch is up to date with `origin/main`.

## Troubleshooting

| Problem | Solution |
|---|---|
| `remote origin already exists` | `git remote set-url origin <url>` |
| `src refspec main does not match any` | Make a commit first; check `git branch` |
| Authentication fails | Use a token or SSH, see Module 03 |
