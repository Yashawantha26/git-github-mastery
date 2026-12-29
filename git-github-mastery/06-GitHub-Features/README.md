# Module 06: Professional GitHub Features

[← Advanced Git](../05-Advanced-Git/README.md) · [Home](../README.md) · [Next: Workflows →](../07-Professional-Workflows/README.md)

## Introduction
GitHub adds planning, review, automation and publishing around your repository.

## Learning objectives
- Run a pull request from branch to merge.
- Organise work with issues, projects and milestones.
- Publish releases and sites.
- Manage access and automation.

## Detailed explanations

### Pull requests (PRs)
A request to merge one branch into another, with discussion and checks. A good PR is small, has a clear title, explains what and why, shows screenshots for UI changes and links its issue (`Closes #12` closes the issue when merged into the default branch).

| Merge button | Result |
|---|---|
| Create a merge commit | Keeps all commits plus a merge commit |
| Squash and merge | One commit |
| Rebase and merge | Commits replayed, no merge commit |

### Code reviews
Reviewers **Comment**, **Approve** or **Request changes**. Review for correctness, clarity, tests and security. Comment on the code, not the person, and explain the reason. A `CODEOWNERS` file (in `.github/`) requests reviewers automatically.

### Issues and Discussions
**Issues** track actionable work: bugs and tasks, with labels and assignees. **Discussions** (enabled in Settings) are for questions, ideas and announcements.

A useful bug report: steps to reproduce, expected result, actual result, environment.

### Forks and upstream
A fork is your server-side copy of someone's repository.
```bash
git clone https://github.com/YOU/project.git && cd project
git remote add upstream https://github.com/OWNER/project.git
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

### Projects and Milestones
**GitHub Projects** gives tables, boards and roadmaps across issues and PRs. A **milestone** groups issues and PRs towards a target and shows progress.

### Releases
A release wraps a tag with notes and downloadable files. **Releases → Draft a new release**, choose a tag such as `v1.0.0`, generate notes, publish. With GitHub CLI:
```bash
gh release create v1.0.0 --generate-notes
```

### Wiki
Long-form documentation in its own Git repository. For documentation that should change with the code, prefer a `docs/` folder.

### GitHub Actions
Automation defined in `.github/workflows/*.yml`. An **event** starts a **workflow**; it has **jobs** that run on **runners**; each job has **steps**.

```yaml
name: CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Run your tests here"
```

### GitHub Pages
Static website hosting from a branch or an Actions workflow. Project sites live at `https://USER.github.io/REPO/`. Pages sites are generally public, so do not put private data there. See [Project 10](../Practical-Projects/PROJECT-10-GitHub-Pages.md).

### Environments
Named deployment targets such as `staging` and `production`, with their own secrets and protection rules such as required reviewers. Availability of some rules depends on the plan.
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo "Deploying"
```

### Permissions and collaborators
Add people under **Settings → Collaborators**. Organisation repositories offer these roles:

| Role | Can |
|---|---|
| Read | View and clone, open issues |
| Triage | Manage issues and PRs without code write access |
| Write | Push branches |
| Maintain | Manage the repository without sensitive or destructive actions |
| Admin | Everything, including settings and deletion |

Personal repositories have just an owner and collaborators.

## Important terminology

| Term | Meaning |
|---|---|
| Base / head branch | PR target / source |
| Draft PR | Not ready for merging |
| Runner | Machine that runs a job |
| Secret | Encrypted value for workflows |

## Commands and syntax
GitHub CLI (`gh`) is optional:

| Task | Command |
|---|---|
| Sign in | `gh auth login` |
| Fork and clone | `gh repo fork OWNER/REPO --clone` |
| New issue | `gh issue create` |
| New PR | `gh pr create --fill` |
| Check out a PR | `gh pr checkout 5` |
| Review | `gh pr review 5 --approve` |
| Merge | `gh pr merge 5 --squash --delete-branch` |

## Examples
```markdown
## What
Adds dark mode toggle.
## Why
Closes #12
## Test
Toggle in the header; reload keeps the choice.
```

## Practical demonstration
Complete [Project 04](../Practical-Projects/PROJECT-04-Pull-Request.md) and [Project 06](../Practical-Projects/PROJECT-06-Open-Source.md).

## Common errors

| Problem | Fix |
|---|---|
| PR shows unrelated commits | Branch from an up-to-date base; rebase |
| Workflow does not run | Check file path, YAML indentation and `on:` |
| Pages gives 404 | Check the source setting and that `index.html` is at the published root |

## Best practices
- One PR, one purpose.
- Give workflows the least permissions they need.
- Write release notes for users, not only developers.

## Interview questions
1. **What is a PR?** A proposal to merge changes, with review.
2. **Issue vs discussion?** Trackable work vs open conversation.
3. **Squash merge benefit?** One clean commit per PR.
4. **What is CI?** Automatically building and testing each change.

## Module summary
Plan with issues, change with branches, review with PRs, verify with Actions and ship with releases or Pages.

## Practice exercises
1. Write an issue, then close it through a PR.
2. Create a milestone with three issues and a project board.
3. Publish release `v0.1.0`.
4. Add the CI workflow and make it fail, then pass.

---
[← Advanced Git](../05-Advanced-Git/README.md) · [Home](../README.md) · [Next: Workflows →](../07-Professional-Workflows/README.md)
