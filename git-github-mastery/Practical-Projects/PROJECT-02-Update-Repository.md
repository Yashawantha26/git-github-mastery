# Project 02: Update an Existing Repository

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-03-Multiple-Branches.md)

## Objective
Make changes safely to a project already on GitHub.

## Requirements
- Project 01 completed

## Step-by-step instructions and commands

### Step 1: Get the latest version

```bash
git clone https://github.com/YOUR_USERNAME/first-repo.git   # only if you have no local copy
cd first-repo
git pull --ff-only
```

### Step 2: Edit and review

```bash
echo "Updated with a second line." >> README.md
git status
git diff
```

### Step 3: Commit and push

```bash
git add README.md
git commit -m "Describe the project"
git push
```

## Expected results
- A new commit appears on GitHub.

## Troubleshooting

| Problem | Solution |
|---|---|
| `rejected ... fetch first` | `git pull --rebase`, then `git push` |
| `Not possible to fast-forward` | Histories diverged: `git pull --rebase` |
| Edited the wrong file | `git restore <file>` before committing (discards the edit) |
