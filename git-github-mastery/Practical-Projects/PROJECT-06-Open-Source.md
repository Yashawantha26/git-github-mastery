# Project 06: Fork and Contribute to Open Source

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-07-Undo-and-Recover.md)

## Objective
Send a change to a repository you do not own.

## Requirements
- GitHub account
- A practice target such as [first-contributions](https://github.com/firstcontributions/first-contributions); read its instructions first

## Step-by-step instructions and commands

### Step 1: Fork

Select **Fork** on the project page.

### Step 2: Clone and connect upstream

```bash
git clone https://github.com/YOUR_USERNAME/first-contributions.git
cd first-contributions
git remote add upstream https://github.com/firstcontributions/first-contributions.git
git remote -v
```

### Step 3: Branch and change

```bash
git switch -c add-your-name
# make the change the project asks for
git add .
git commit -m "Add YOUR_NAME to contributors"
git push -u origin add-your-name
```

### Step 4: Open a PR

Choose **Compare & pull request** and follow the project's template.

### Step 5: Stay up to date

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

## Expected results
- An open PR on the original repository.

## Troubleshooting

| Problem | Solution |
|---|---|
| Permission denied on push | Push to your fork (`origin`), not `upstream` |
| PR contains extra commits | Branch from an updated `main` |
