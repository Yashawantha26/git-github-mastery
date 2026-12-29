# Project 03: Work with Multiple Branches

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-04-Pull-Request.md)

## Objective
Develop two features independently and merge both.

## Requirements
- Basic commit skills

## Step-by-step instructions and commands

### Step 1: Set up

```bash
mkdir branches-lab && cd branches-lab && git init -b main
echo "Home" > index.txt && git add . && git commit -m "Add home"
```

### Step 2: First feature

```bash
git switch -c feature/about
echo "About" > about.txt && git add . && git commit -m "Add about page"
```

### Step 3: Second feature from main

```bash
git switch main
git switch -c feature/contact
echo "Contact" > contact.txt && git add . && git commit -m "Add contact page"
```

### Step 4: Merge both

```bash
git switch main
git merge feature/about
git merge --no-edit feature/contact
git log --oneline --graph
```

### Step 5: Clean up

```bash
git branch -d feature/about feature/contact
```

## Expected results
- First merge is a fast-forward; the second creates a merge commit.
- All three text files exist on `main`.

## Troubleshooting

| Problem | Solution |
|---|---|
| An editor opens | Save and close it, or use `--no-edit` |
| A file disappears after switching | It belongs to the other branch; switch back or merge |
