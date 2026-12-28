# Project 07: Undo Mistakes and Recover Commits

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-08-Team-Collaboration.md)

## Objective
Practise every level of undo in a safe lab.

## Requirements
- A throwaway folder

## Step-by-step instructions and commands

### Step 1: Set up

```bash
mkdir undo-lab && cd undo-lab && git init -b main
echo one > f.txt && git add . && git commit -m "one"
echo two >> f.txt && git commit -am "two"
echo three >> f.txt && git commit -am "three"
```

### Step 2: Discard and unstage

```bash
echo junk >> f.txt
git add f.txt
git restore --staged f.txt
git restore f.txt
```

### Step 3: Revert

```bash
git revert --no-edit HEAD
cat f.txt      # "three" is gone
```

### Step 4: Reset and recover

```bash
git reset --hard HEAD~2
git reflog
git reset --hard 'HEAD@{1}'
```

### Step 5: Recover a deleted branch

```bash
git switch -c temp && echo x > x.txt && git add . && git commit -m "temp work"
git switch main
git branch -D temp          # note the hash it prints
git branch recovered <hash>
```

## Expected results
- All commits are visible again with `git log --oneline --all`.

## Troubleshooting

| Problem | Solution |
|---|---|
| PowerShell error with `HEAD@{1}` | Keep the quotes |
| Unsure which entry | Inspect with `git show <hash>` |
