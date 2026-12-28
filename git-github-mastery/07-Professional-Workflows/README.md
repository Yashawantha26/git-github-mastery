# Module 07: Professional Workflows

[← GitHub Features](../06-GitHub-Features/README.md) · [Home](../README.md) · [Next: Security →](../08-Git-Security/README.md)

## Introduction
A workflow is a team's agreement on how changes travel from idea to users.

## Learning objectives
- Compare Git Flow, GitHub Flow and trunk-based development.
- Contribute to open source.
- Handle team conflicts and version releases.

## Detailed explanations

### Individual developer
`main` stays working. Make a short branch for anything risky, commit often, push daily, tag milestones.

### Team collaboration
Issue → branch → commits → push → PR → review and CI → merge → delete branch → deploy.

### Fork and pull request
Used when you lack write access: fork, clone, add `upstream`, branch, push to your fork, open a PR to the original.

### GitHub Flow
```mermaid
gitGraph
    commit
    branch feature
    commit
    commit
    checkout main
    merge feature
```
One long-lived branch, `main`, that is always deployable. Good for web applications with continuous deployment.

### Git Flow

| Branch | Starts from | Merges into |
|---|---|---|
| `main` | — | Released code, tagged |
| `develop` | `main` | Integration |
| `feature/*` | `develop` | `develop` |
| `release/*` | `develop` | `main` and `develop` |
| `hotfix/*` | `main` | `main` and `develop` |

Suits scheduled releases and several supported versions; heavy for small teams.

### Trunk-based development
Everyone integrates into `main` at least daily, using tiny branches and **feature flags** to hide unfinished work. Requires strong automated tests.

| | GitHub Flow | Git Flow | Trunk-based |
|---|---|---|---|
| Complexity | Low | High | Low process, high discipline |
| Release style | Continuous | Scheduled | Continuous |
| Branch life | Days | Weeks | Hours to a day |

### Open-source contribution
1. Read `README`, `CONTRIBUTING`, licence and code of conduct.
2. Find an issue labelled `good first issue`.
3. Ask before starting large work.
4. Follow the project's style and tests.
5. Respond politely to review.

### Working with multiple developers
- Divide work to reduce overlapping files.
- Pull or rebase frequently.
- Agree on formatting tools so diffs stay small.
- Never force push shared branches.

### Handling conflicts professionally
Understand both changes (`git log --merge -p`), ask the other author when intent is unclear, resolve, run tests, and mention the resolution in the PR.

### Version management and Semantic Versioning
`MAJOR.MINOR.PATCH`, for example `2.4.1`:

| Part | Increase when | Example |
|---|---|---|
| MAJOR | Incompatible API change | `1.9.3 → 2.0.0` |
| MINOR | Backwards-compatible feature | `1.9.3 → 1.10.0` |
| PATCH | Backwards-compatible fix | `1.9.3 → 1.9.4` |

Versions below `1.0.0` may change at any time. Pre-releases look like `2.0.0-beta.1`. Keep a `CHANGELOG.md` with Added, Changed, Fixed and Removed sections.

## Important terminology

| Term | Meaning |
|---|---|
| Trunk | The main integration branch |
| Feature flag | Switch that hides code at run time |
| Release branch | Stabilises a version |
| Backport | Apply a fix to an older version |

## Commands and syntax

| Task | Syntax |
|---|---|
| Update a branch | `git fetch && git rebase origin/main` |
| Tag a release | `git tag -a vX.Y.Z -m "<msg>"` |
| Backport | `git cherry-pick -x <commit>` |
| Describe a build | `git describe --tags` |

## Examples
Git Flow hotfix with plain Git:
```bash
git switch -c hotfix/1.0.1 main
# fix
git commit -am "fix: correct tax rounding"
git switch main && git merge --no-ff hotfix/1.0.1
git tag -a v1.0.1 -m "1.0.1"
git switch develop && git merge --no-ff hotfix/1.0.1
git branch -d hotfix/1.0.1
git push origin main develop v1.0.1
```

## Practical demonstration
Complete [Project 08](../Practical-Projects/PROJECT-08-Team-Collaboration.md).

## Common errors

| Problem | Fix |
|---|---|
| Huge, unreviewable PR | Split by feature or layer |
| Hotfix missing from `develop` | Merge or cherry-pick it there too |
| Branches drift for weeks | Integrate daily; use feature flags |

## Best practices
- Pick the simplest workflow that meets your release needs.
- Write it down in `CONTRIBUTING.md`.
- Automate checks so reviewers focus on design.

## Interview questions
1. **When would you use Git Flow?** Scheduled or multi-version releases.
2. **What is trunk-based development?** Frequent integration into one branch.
3. **Which number changes for a new compatible feature?** MINOR.
4. **Why fork?** To propose changes without write access.

## Module summary
GitHub Flow is a good default. Git Flow adds structure; trunk-based development favours speed with strong testing.

## Practice exercises
1. Simulate a Git Flow release and hotfix.
2. Choose versions for: a typo fix, a new endpoint, a removed endpoint.
3. Write a team workflow document for four developers.
4. Find three beginner issues and read each project's contribution guide.

---
[← GitHub Features](../06-GitHub-Features/README.md) · [Home](../README.md) · [Next: Security →](../08-Git-Security/README.md)
