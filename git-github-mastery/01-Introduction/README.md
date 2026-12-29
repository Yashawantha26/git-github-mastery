# Module 01: Introduction to Version Control

[Home](../README.md) · [Next: Git Fundamentals →](../02-Git-Fundamentals/README.md)

## Introduction
You have probably saved files as `report-final.docx`, `report-final-2.docx` and `report-really-final.docx`. Version control solves that problem properly: one file name, a complete history, and the ability to go back.

## Learning objectives
- Explain version control, Git and GitHub.
- Compare centralized and distributed systems.
- Describe the working directory, staging area, local repository and remote repository.
- Install and configure Git, then make your first commit.

## Detailed explanations

### What is version control?
A system that records changes to files over time, so you can see who changed what, when and why, and restore earlier versions. **Real-world example:** save points in a video game.

### What is Git? What is GitHub?
**Git** is a free, open-source, distributed version control system created by Linus Torvalds in 2005. It runs on your computer and works offline.

**GitHub** is a website that hosts Git repositories and adds collaboration tools: pull requests, issues, automation and web hosting.

| | Git | GitHub |
|---|---|---|
| What | Tool | Online service |
| Where | Your computer | Cloud |
| Internet needed | No | Yes |
| Does | Tracks history | Shares and reviews it |
| Alternatives | Mercurial, Subversion | GitLab, Bitbucket |

### Why developers use Git
- Undo mistakes safely.
- Try ideas on branches without breaking working code.
- Let many people work on one project.
- Back up work on a remote.
- Show a public portfolio to employers.

### Centralized vs distributed

| Centralized (for example Subversion) | Distributed (Git) |
|---|---|
| One server holds the history | Every clone holds the full history |
| Most operations need the server | Commit, log, diff and branch work offline |
| Server loss can lose history | Any clone can restore it |

**Analogy:** centralized is one library book everyone must visit; distributed gives each reader a full copy and a way to exchange notes.

### Git architecture

```mermaid
flowchart LR
    W[Working directory] -- git add --> S[Staging area]
    S -- git commit --> L[Local repository]
    L -- git push --> R[(Remote repository)]
    R -- git fetch --> L
    L -- git switch / merge --> W
```

| Area | Meaning | Kitchen analogy |
|---|---|---|
| Working directory | Files you edit | Chopping board |
| Staging area (index) | Changes chosen for the next commit | Plate being assembled |
| Local repository (`.git`) | Saved commits | Your recipe diary |
| Remote repository | Shared copy, such as on GitHub | Published cookbook |

Internally Git stores **blobs** (file contents), **trees** (folders), **commits** (a snapshot plus author, message and parent) and **tags**. Each is identified by a hash of its content, which makes tampering detectable. A **branch** is just a small pointer to a commit, and `HEAD` points to where you are now.

### Installing Git

**Windows:** download the installer from [git-scm.com](https://git-scm.com/), or run:
```powershell
winget install --id Git.Git -e --source winget
```
The installer includes **Git Bash**. The defaults are suitable for beginners.

**macOS:**
```bash
xcode-select --install     # Apple's command line tools
brew install git           # or, if you use Homebrew
```

**Linux:**
```bash
sudo apt update && sudo apt install git   # Debian, Ubuntu
sudo dnf install git                      # Fedora
sudo pacman -S git                        # Arch
```

Verify with `git --version`.

### Configuring Git

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --list --show-origin
```

Line endings: on Windows use `git config --global core.autocrlf true`; on macOS and Linux use `input`.

Tip: GitHub offers a private `noreply` email under **Settings → Emails** if you do not want your address in public commits.

## Important terminology

| Term | Meaning |
|---|---|
| Repository (repo) | A project plus its history |
| Commit | A saved snapshot |
| Branch | A movable line of development |
| Clone | A full copy of a repository |
| Remote | A named link to another copy |
| HEAD | Your current position |
| Hash (SHA) | A commit's unique ID |

## Commands and syntax

| Command | Syntax |
|---|---|
| Check version | `git --version` |
| Set a value | `git config --global <key> <value>` |
| Create a repo | `git init [folder]` |
| Get help | `git help <command>` |

## Examples
```bash
git config --get user.name
git help commit
```

## Practical demonstration: your first project

```bash
mkdir hello-git
cd hello-git
git init -b main
echo "Hello Git" > hello.txt
git status                      # hello.txt is untracked
git add hello.txt
git commit -m "Add hello file"
git log --oneline               # one commit
```

## Common errors

| Message | Cause | Fix |
|---|---|---|
| `git: command not found` | Git not installed or not on PATH | Install, then reopen the terminal |
| `Author identity unknown` | Name and email not set | Run the two `git config` commands above |
| `not a git repository` | Wrong folder | `cd` into the project or run `git init` |

## Best practices
- Configure identity before the first commit.
- One project, one repository.
- Never run `git init` in your home or Desktop folder.

## Interview questions
1. **Git vs GitHub?** Git is the version control tool; GitHub hosts Git repositories and adds collaboration features.
2. **Why "distributed"?** Each clone carries the full history.
3. **What is the staging area for?** Choosing exactly what goes into the next commit.
4. **What is in `.git`?** Objects, references, configuration and the index. Deleting it removes the history.

## Module summary
Git records snapshots. Changes move from the working directory to the staging area to the local repository, and then to a remote such as GitHub.

## Practice exercises
1. Install Git and record the version.
2. Set your name, email and default branch, then list the settings.
3. Create a repository with two files and commit them separately.
4. Draw the four areas and label the commands between them.

---
[Home](../README.md) · [Next: Git Fundamentals →](../02-Git-Fundamentals/README.md)
