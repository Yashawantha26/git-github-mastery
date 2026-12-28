# Module 03: GitHub Fundamentals

[← Git Fundamentals](../02-Git-Fundamentals/README.md) · [Home](../README.md) · [Next: Branching and Merging →](../04-Branching-Merging/README.md)

## Introduction
GitHub is where your local history becomes shareable. This module covers accounts, repositories, synchronising and authentication.

## Learning objectives
- Create an account and a repository.
- Connect a local project and synchronise it.
- Authenticate with HTTPS tokens or SSH.
- Present repositories and your profile professionally.

## Detailed explanations

### Creating an account
Sign up at [github.com](https://github.com/), verify your email and turn on two-factor authentication. Choose a professional username because it appears in your repository URLs.

### Creating a repository
Select **+ → New repository**, enter a name and choose visibility.

| Public | Private |
|---|---|
| Anyone can see it | Only you and people you invite |
| Good for portfolios and open source | Good for coursework rules, client or unfinished work |

If you already have a local project, **do not** tick "Add a README", a licence or `.gitignore`. An empty repository avoids conflicting histories on the first push.

### Connecting a local project
```bash
git remote add origin https://github.com/USER/REPO.git
git branch -M main
git push -u origin main
git remote -v
```
`origin` is only a conventional name. `-u` records the upstream so later you can type `git push`.

### clone, fetch, pull, push

| Command | Direction | Changes your files? |
|---|---|---|
| `git clone` | GitHub → new folder | Creates them |
| `git fetch` | GitHub → `.git` | No |
| `git pull` | fetch, then merge or rebase | Yes |
| `git push` | you → GitHub | No |

**Analogy:** fetch is checking the post box; pull is reading the letters and filing them.

Choose a pull behaviour once:
```bash
git config --global pull.ff only       # safest: stop if histories diverged
git config --global pull.rebase true   # alternative: replay your commits on top
```

### Authentication
GitHub does not accept account passwords for Git operations. Use one of these.

**HTTPS with a Personal Access Token (PAT)**
1. GitHub → **Settings → Developer settings → Personal access tokens**.
2. Prefer a **fine-grained** token: pick the repositories, grant **Contents: Read and write**, set an expiry.
3. When Git asks for a password, paste the token.

Git Credential Manager (included with Git for Windows) can instead sign you in through the browser and store the credential securely.

**SSH**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub     # copy this PUBLIC key
```
Add it under **Settings → SSH and GPG keys → New SSH key**, then test with `ssh -T git@github.com` and use `git@github.com:USER/REPO.git` as the remote URL.

In Windows PowerShell (as administrator, once):
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

### The README
The front page of a repository. Include: title, one-line description, screenshot, features, installation, usage, contribution notes and licence.

### Repository management
In **Settings** you can rename, change the default branch, archive (read-only), transfer or delete. Add a description and **topics** so people can find the project. Without a licence file, others do not get permission to reuse your code.

### Profile optimisation
- Create a public repository named exactly like your username; its `README.md` appears on your profile.
- Pin up to six of your best repositories.
- Each pinned project needs a clear README and, ideally, a live demo.
- Add a photo, short bio and contact link.
- Quality matters more than a full contribution graph.

## Important terminology

| Term | Meaning |
|---|---|
| origin | Default name of your main remote |
| upstream | The branch yours tracks; also the original repo of a fork |
| Remote-tracking branch | Local record such as `origin/main` |
| PAT | Token used in place of a password |

## Commands and syntax

| Command | Syntax |
|---|---|
| Add remote | `git remote add <name> <url>` |
| Change URL | `git remote set-url <name> <url>` |
| Push | `git push -u <remote> <branch>` |
| Fetch | `git fetch [--prune]` |
| Pull | `git pull [--ff-only \| --rebase]` |
| Clone | `git clone <url> [folder]` |

## Examples
```bash
git clone https://github.com/USER/REPO.git
git fetch && git log --oneline main..origin/main   # incoming commits
git log --oneline origin/main..main                # outgoing commits
```

## Practical demonstration
Follow [Project 01](../Practical-Projects/PROJECT-01-First-Repository.md), then [Project 02](../Practical-Projects/PROJECT-02-Update-Repository.md).

## Common errors

| Message | Fix |
|---|---|
| `remote origin already exists` | `git remote set-url origin <url>` |
| `rejected ... fetch first` | `git pull --rebase`, then push |
| `Authentication failed` | Use a valid token or SSH, not your password |
| `Permission denied (publickey)` | Add the public key; check `ssh-add -l` |

More: [Common Errors](../Troubleshooting/COMMON-ERRORS.md).

## Best practices
- Pull before you start work.
- Give tokens the least permission and a short expiry.
- Never put a token inside a remote URL or a file.

## Interview questions
1. **fetch vs pull?** Fetch only downloads; pull also integrates.
2. **clone vs fork?** Clone copies to your computer; fork copies to your GitHub account.
3. **Why a PAT?** It is scoped, expiring and revocable.
4. **What does `-u` do?** Sets the upstream branch.

## Module summary
Create a repository, add it as `origin`, authenticate securely, then use push and pull to stay synchronised.

## Practice exercises
1. Create a public repository and push a project.
2. Edit the README on GitHub, then fetch, compare and pull.
3. Switch a remote from HTTPS to SSH.
4. Create a profile README and pin two repositories.

---
[← Git Fundamentals](../02-Git-Fundamentals/README.md) · [Home](../README.md) · [Next: Branching and Merging →](../04-Branching-Merging/README.md)
