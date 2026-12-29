# Project 04: Create and Merge a Pull Request

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-05-Merge-Conflict.md)

## Objective
Propose a change and merge it through GitHub.

## Requirements
- A repository on GitHub that you own

## Step-by-step instructions and commands

### Step 1: Create a branch

```bash
git switch main && git pull
git switch -c docs/usage
echo "## Usage" >> README.md
git commit -am "docs: add usage section"
git push -u origin docs/usage
```

### Step 2: Open the PR

On GitHub choose **Compare & pull request**. Confirm base `main` and compare `docs/usage`. Describe what and why.

### Step 3: Review

Open **Files changed**, add a comment, and push another commit to see the PR update.

### Step 4: Merge

Choose **Squash and merge**, confirm, then **Delete branch**.

### Step 5: Update your computer

```bash
git switch main
git pull
git branch -D docs/usage
git fetch --prune
```

## Expected results
- The PR shows **Merged** and `main` contains the section.
- `-D` is needed because a squash merge creates a new commit.

## Troubleshooting

| Problem | Solution |
|---|---|
| No compare button | Check the branch was pushed |
| Conflicts reported | Merge `origin/main` into your branch, resolve, push |
| Merge blocked | A protection rule needs a review or passing check |
