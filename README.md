<div align="center">

<img src="assets/hero.svg" alt="Decorative banner showing a Git branch and merge" width="100%">

# Git & GitHub Mastery

### Complete Beginner-to-Pro Guide

<img src="assets/typing.svg" alt="Example Git commands: commit, switch and push" width="520">

<p>
  <img src="assets/badge-git.svg" alt="Git" height="28">
  <img src="assets/badge-github.svg" alt="GitHub" height="28">
  <img src="assets/badge-level.svg" alt="Beginner to Pro" height="28">
  <img src="assets/badge-modules.svg" alt="10 Modules" height="28">
  <a href="LICENSE"><img src="assets/badge-license.svg" alt="MIT License" height="28"></a>
</p>

A practical guide to version control and professional development, from your first commit to team workflows.

*Learn the command. Understand the reason. Build the habit.*

</div>

## Table of Contents

- [About This Repository](#about-this-repository)
- [Learning Roadmap](#learning-roadmap)
- [Essential Git Commands](#essential-git-commands)
- [Git Workflow](#git-workflow)
- [Practical Learning](#practical-learning)
- [Troubleshooting](#troubleshooting)
- [Free Learning Resources](#free-learning-resources)
- [Quick Start](#quick-start)
- [About the Developer](#about-the-developer)
- [Support and Contribute](#support-and-contribute)

<img src="assets/divider.svg" alt="" width="100%">

## About This Repository

> Learn the technology behind modern software development: understand version control, collaborate with developers and manage projects like a professional.

This repository is for **college students, beginners, developers, job seekers** and anyone preparing for interviews. By working through it you will:

- Understand Git and version control.
- Use essential and advanced Git commands.
- Create and manage GitHub repositories.
- Work confidently with branches, merges and pull requests.
- Follow professional team workflows.
- Gain hands-on practice and prepare for technical interviews.

**Start here:** [Complete course index](git-github-mastery/README.md)

<img src="assets/divider.svg" alt="" width="100%">

## Learning Roadmap

```mermaid
flowchart TD
    A["Foundations<br>01 to 03"] --> B["Branching and Advanced Git<br>04 to 05"]
    B --> C["Professional Practice<br>06 to 09"]
    C --> D["Interview Preparation<br>10"]
```

| Module | Learning area | Topics |
|:---:|---|---|
| 01 | [Introduction to Git](git-github-mastery/01-Introduction/README.md) | Version control, installation, configuration |
| 02 | [Git Fundamentals](git-github-mastery/02-Git-Fundamentals/README.md) | Init, add, commit, status, log |
| 03 | [GitHub Fundamentals](git-github-mastery/03-GitHub-Fundamentals/README.md) | Repositories, clone, push, pull, authentication |
| 04 | [Branching and Merging](git-github-mastery/04-Branching-Merging/README.md) | Branches, merges, conflicts |
| 05 | [Advanced Git](git-github-mastery/05-Advanced-Git/README.md) | Rebase, reset, revert, stash, reflog |
| 06 | [GitHub Professional Features](git-github-mastery/06-GitHub-Features/README.md) | Issues, pull requests, Actions, Pages |
| 07 | [Professional Git Workflows](git-github-mastery/07-Professional-Workflows/README.md) | Git Flow, GitHub Flow, versioning |
| 08 | [Git Security](git-github-mastery/08-Git-Security/README.md) | SSH, tokens, secrets |
| 09 | [Real-World Development](git-github-mastery/09-Real-World-Development/README.md) | Language stacks, deployment, CI/CD |
| 10 | [Interview and Practical Preparation](git-github-mastery/10-Interview-Preparation/README.md) | Questions, exercises, scenarios |

<img src="assets/divider.svg" alt="" width="100%">

## Essential Git Commands

### Basic

| Command | Explanation | Practical example |
|---|---|---|
| `git --version` | Check the installed version | `git --version` |
| `git init` | Create a repository | `git init -b main` |
| `git clone` | Copy a repository | `git clone https://github.com/Yashawantha26/git-github-mastery.git` |
| `git status` | Show what changed | `git status -s` |
| `git add` | Stage changes | `git add .` |
| `git commit` | Save a snapshot | `git commit -m "Add login page"` |
| `git log` | View history | `git log --oneline` |

### Intermediate

| Command | Explanation | Practical example |
|---|---|---|
| `git branch` | List or create branches | `git branch -a` |
| `git switch` | Create or change branch | `git switch -c feature/profile` |
| `git merge` | Combine branches | `git merge feature/profile` |
| `git fetch` | Download without merging | `git fetch origin` |
| `git pull` | Download and integrate | `git pull --ff-only` |
| `git push` | Upload commits | `git push -u origin main` |
| `git stash` | Set unfinished work aside | `git stash push -m "half-done form"` |

### Advanced

| Command | Explanation | Practical example |
|---|---|---|
| `git rebase` | Replay commits on a new base | `git rebase main` |
| `git cherry-pick` | Copy one commit | `git cherry-pick a1b2c3d` |
| `git revert` | Undo with a new commit | `git revert HEAD` |
| `git reset` | Move the branch back | `git reset --soft HEAD~1` |
| `git reflog` | Find lost commits | `git reflog -n 10` |
| `git bisect` | Find the commit that broke something | `git bisect start` |

> **Caution:** do not rebase or reset commits that other people are already using.

**Command reference:** [Cheat sheet](git-github-mastery/Command-Reference/COMMANDS-CHEATSHEET.md) · [Basic](git-github-mastery/Command-Reference/BASIC-COMMANDS.md) · [Intermediate](git-github-mastery/Command-Reference/INTERMEDIATE-COMMANDS.md) · [Advanced](git-github-mastery/Command-Reference/ADVANCED-COMMANDS.md)

<img src="assets/divider.svg" alt="" width="100%">

## Git Workflow

```mermaid
flowchart TD
    W["Working Directory"] -->|git add| S["Staging Area"]
    S -->|git commit| L["Local Repository"]
    L -->|git push| R["Remote Repository"]
    R -->|git fetch| L
    L -->|git merge| W
```

**In plain text:** Working Directory → Staging Area → Local Repository → Remote Repository

| Command | What it does |
|---|---|
| `git init` | Creates a local repository in your project folder |
| `git add` | Moves changes from the working directory to the staging area |
| `git commit` | Saves staged changes in the local repository |
| `git push` | Sends local commits to the remote repository |
| `git fetch` | Downloads remote commits without changing your files |
| `git merge` | Combines another branch into your current branch |
| `git pull` | Fetches, then integrates by merge or rebase |

<img src="assets/divider.svg" alt="" width="100%">

## Practical Learning

| # | Project | You practise |
|:---:|---|---|
| 01 | [Create and push a first repository](git-github-mastery/Practical-Projects/PROJECT-01-First-Repository.md) | Init, commit, push |
| 02 | [Update an existing repository](git-github-mastery/Practical-Projects/PROJECT-02-Update-Repository.md) | Pull, edit, push |
| 03 | [Work with multiple branches](git-github-mastery/Practical-Projects/PROJECT-03-Multiple-Branches.md) | Branch and merge |
| 04 | [Create and merge a pull request](git-github-mastery/Practical-Projects/PROJECT-04-Pull-Request.md) | Review on GitHub |
| 05 | [Resolve a merge conflict](git-github-mastery/Practical-Projects/PROJECT-05-Merge-Conflict.md) | Conflict resolution |
| 06 | [Fork and contribute to open source](git-github-mastery/Practical-Projects/PROJECT-06-Open-Source.md) | Forks and upstream |
| 07 | [Undo mistakes and recover commits](git-github-mastery/Practical-Projects/PROJECT-07-Undo-and-Recover.md) | Revert, reset, reflog |
| 08 | [Collaborate with a development team](git-github-mastery/Practical-Projects/PROJECT-08-Team-Collaboration.md) | Issues and reviews |
| 09 | [Automate with GitHub Actions](git-github-mastery/Practical-Projects/PROJECT-09-GitHub-Actions.md) | Continuous integration |
| 10 | [Deploy with GitHub Pages](git-github-mastery/Practical-Projects/PROJECT-10-GitHub-Pages.md) | Website deployment |

**More practice**

- [50 practical exercises](git-github-mastery/10-Interview-Preparation/EXERCISES.md)
- [Developer scenarios and command challenges](git-github-mastery/10-Interview-Preparation/SCENARIOS-AND-CHALLENGES.md)
- [Mini projects and workflow case studies](git-github-mastery/10-Interview-Preparation/MINI-PROJECTS-AND-CASE-STUDIES.md)
- [100 Git interview questions](git-github-mastery/10-Interview-Preparation/GIT-INTERVIEW-QUESTIONS.md)
- [50 GitHub interview questions](git-github-mastery/10-Interview-Preparation/GITHUB-INTERVIEW-QUESTIONS.md)

<img src="assets/divider.svg" alt="" width="100%">

## Troubleshooting

| Error | Solution |
|---|---|
| `not a git repository` | Move into the project folder, or run `git init` |
| `Author identity unknown` | Set `user.name` and `user.email` with `git config --global` |
| `remote origin already exists` | `git remote set-url origin <url>` |
| `failed to push some refs` (fetch first) | `git pull --rebase`, then `git push` |
| `Permission denied (publickey)` | Add your SSH public key to GitHub |
| `CONFLICT (content)` | Edit the files, `git add` them, then `git commit` |

Full guide: [Common errors and solutions](git-github-mastery/Troubleshooting/COMMON-ERRORS.md)

<img src="assets/divider.svg" alt="" width="100%">

## Free Learning Resources

| Platform | Resource |
|---|---|
| Git | [Official website](https://git-scm.com/) |
| GitHub | [GitHub Docs](https://docs.github.com/) |
| Git Book | [Pro Git](https://git-scm.com/book/en/v2) |
| GitHub Skills | [Interactive courses](https://skills.github.com/) |
| Learn Git Branching | [Visual practice](https://learngitbranching.js.org/) |
| Atlassian | [Git tutorials](https://www.atlassian.com/git/tutorials) |

More: [Official resources](git-github-mastery/Resources/OFFICIAL-RESOURCES.md) · [Videos](git-github-mastery/Resources/VIDEO-LEARNING.md) · [Practice platforms](git-github-mastery/Resources/PRACTICE-PLATFORMS.md)

<img src="assets/divider.svg" alt="" width="100%">

## Quick Start

```bash
git clone https://github.com/Yashawantha26/git-github-mastery.git
cd git-github-mastery
code .    # optional: opens the folder in VS Code
```

The lessons are in the `git-github-mastery` folder. Begin with [Module 01](git-github-mastery/01-Introduction/README.md).

<img src="assets/divider.svg" alt="" width="100%">

## About the Developer

<div align="center">

### Yashawantha H M

**Computer Science Engineering Student | Aspiring Software Engineer | AI & Python Enthusiast**

Passionate about software development, artificial intelligence, open-source technologies and building real-world applications.

<p>
  <a href="https://github.com/Yashawantha26"><img src="assets/button-github.svg" alt="GitHub" height="36"></a>
  <a href="https://www.linkedin.com/in/yashawantha-h-m-48813833a/"><img src="assets/button-linkedin.svg" alt="LinkedIn" height="36"></a>
  <a href="https://leetcode.com/u/YashawanthaHM/"><img src="assets/button-leetcode.svg" alt="LeetCode" height="36"></a>
</p>

</div>

## Support and Contribute

If this repository helps you learn:

- Star the repository and share it with friends.
- Fork it and practise.
- Improve it: read the [contribution guide](git-github-mastery/CONTRIBUTING.md).

See also the [changelog](git-github-mastery/CHANGELOG.md), the [upload guide](git-github-mastery/GITHUB-UPLOAD-GUIDE.md) and the [MIT License](LICENSE).

<div align="center">

<img src="assets/footer.svg" alt="" width="100%">

**Developed and Maintained by Yashawantha H M**

*Learn Today. Build Tomorrow. Grow Every Day.*

</div>
