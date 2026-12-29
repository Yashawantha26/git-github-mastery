# Project 05: Resolve a Merge Conflict

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-06-Open-Source.md)

## Objective
Create a conflict on purpose and resolve it.

## Requirements
- Git installed

## Step-by-step instructions and commands

### Step 1: Create diverging branches

```bash
mkdir conflict-lab && cd conflict-lab && git init -b main
echo "Welcome" > greet.txt && git add . && git commit -m "Add greeting"
git switch -c feature/hello
echo "Hello, friend" > greet.txt && git commit -am "Say hello"
git switch main
echo "Welcome, user" > greet.txt && git commit -am "Address the user"
```

### Step 2: Merge

```bash
git merge feature/hello
git status
```

### Step 3: Edit `greet.txt`

Replace the whole marked block with `Hello and welcome, user`.

### Step 4: Finish

```bash
git diff --check
git add greet.txt
git commit -m "Merge feature/hello"
git log --oneline --graph
```

## Expected results
- `git status` is clean and the graph shows a merge commit.

## Troubleshooting

| Problem | Solution |
|---|---|
| Unsure what to keep | `git merge --abort` and ask the other author |
| Markers were committed | Edit the file and make a fix commit |
