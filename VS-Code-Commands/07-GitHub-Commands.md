# 07 — GitHub Commands and Collaboration

## Git vs GitHub
- **Git:** local version-control software; commits and branches can exist without internet.
- **GitHub:** a hosted platform for Git repositories, issues, pull requests, releases, permissions and automation.

## Create an account and repository
1. Create an account at [github.com](https://github.com/).
2. Verify your email and enable multi-factor authentication.
3. Create a new repository. For an existing local project, avoid initialising it with a README/license if you want the simplest first push; GitHub can still be connected if histories differ, but extra reconciliation may be needed.
4. Copy the repository's HTTPS or SSH URL.

## First-time upload from an existing local project
```powershell
cd C:\path\to\MyProject
git init
git branch -M main
git add .
git status
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
git push -u origin main
```
Replace the URL with the actual repository URL. If GitHub prompts for HTTPS authentication, use the supported browser sign-in / Git Credential Manager flow or a token stored securely by the credential manager. Never paste a token into a command, source file, screenshot or chat.

## Remote commands
| Command | Purpose | Example |
|---|---|---|
| `git remote` | List remote names | `git remote` |
| `git remote -v` | Show fetch/push URLs | `git remote -v` |
| `git remote add origin URL` | Add remote | `git remote add origin https://github.com/user/repo.git` |
| `git remote set-url origin URL` | Change remote URL | `git remote set-url origin <new-url>` |
| `git remote remove origin` | Remove remote link | `git remote remove origin` |
| `git push` | Send commits | `git push` |
| `git push -u origin main` | Push and set upstream | first push of main |
| `git fetch` | Download remote refs without integrating | `git fetch origin` |
| `git pull` | Fetch and integrate | `git pull --ff-only` (safe fast-forward preference) |
| `git clone URL` | Copy remote repository | `git clone https://github.com/user/repo.git` |

## HTTPS and SSH authentication
**HTTPS:** easiest for many users. Modern Git for Windows commonly integrates Git Credential Manager, which can open a browser sign-in. Follow the current GitHub authentication prompts. Do not use your GitHub account password as a Git password.

**SSH:** uses a key pair. The public key is uploaded to GitHub; the private key stays on your device and must never be shared.
```powershell
ssh-keygen -t ed25519 -C "you@example.com"
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $HOME\.ssh\id_ed25519
Get-Content $HOME\.ssh\id_ed25519.pub
ssh -T git@github.com
```
Copy only the `.pub` public key into GitHub → Settings → SSH and GPG keys. The private `id_ed25519` file is secret. Service commands may require an elevated PowerShell session; Git Bash can use `eval "$(ssh-agent -s)"` and `ssh-add ~/.ssh/id_ed25519`.

## Clone and update
```powershell
cd C:\Projects
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
git status
git pull --ff-only
```

## GitHub collaboration concepts
- **Fork:** your own GitHub-side copy of another user's repository.
- **Pull request (PR):** proposes merging changes from one branch/repository into another; review checks and discussion happen before merge.
- **Issue:** tracks a bug, task or discussion.
- **Release:** a versioned project publication, often with notes and downloadable assets.
- **Collaborator:** a person granted repository access by an owner/admin.
- **GitHub Pages:** hosts supported static websites from a repository/branch or build workflow. It does not run arbitrary server-side PHP or Python applications.

## Typical fork workflow
1. Fork the upstream repository on GitHub.
2. Clone your fork.
3. Add upstream: `git remote add upstream https://github.com/ORIGINAL_OWNER/REPO.git`.
4. Create a branch, make a focused change, test and commit.
5. Push your branch to your fork: `git push -u origin feature/fix-docs`.
6. Open a pull request from your fork branch to the upstream project.

## Keep credentials out of Git
Use `.gitignore` for `.env`, private keys and local config. If credentials leak, revoke/rotate them immediately. Git history is persistent; removing a file in a later commit is not enough.
