# Project 08: Collaborate with a Development Team

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-09-GitHub-Actions.md)

## Objective
Run a small team cycle with issues, branches and reviews.

## Requirements
- Two people, or two GitHub accounts and folders
- A shared repository

## Step-by-step instructions and commands

### Step 1: Set up

The owner adds the collaborator under **Settings → Collaborators** and protects `main` to require a PR.

### Step 2: Plan

Create two issues and assign one each.

### Step 3: Each developer works

```bash
git clone https://github.com/OWNER/team-app.git && cd team-app
git switch -c feature/1-navbar
# work
git add . && git commit -m "feat: add navbar"
git push -u origin feature/1-navbar
```

### Step 4: Review

Open a PR containing `Closes #1`. The other developer reviews and approves.

### Step 5: Second developer updates

```bash
git fetch
git rebase origin/main      # only your own branch
git push --force-with-lease
```

### Step 6: Release

```bash
git switch main && git pull
git tag -a v0.1.0 -m "First team release"
git push origin v0.1.0
```

## Expected results
- Both issues closed, two merged PRs and a tag.

## Troubleshooting

| Problem | Solution |
|---|---|
| Cannot push to `main` | That is the protection working: use a PR |
| Lease rejected | Fetch and inspect; someone else pushed to your branch |
