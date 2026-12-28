# Mini Projects and Workflow Case Studies

[← Scenarios](SCENARIOS-AND-CHALLENGES.md) · [Module 10](README.md) · [Home](../README.md)

## Mini projects

| Project | Build | Git skills to show |
|---|---|---|
| Portfolio site | HTML and CSS on Pages | Branches, PRs, deployment |
| Calculator | JavaScript with tests | CI, tags, releases |
| Study notes | Markdown collection | Issues, milestones |
| Team recipe book | Each member adds recipes | Forks, reviews, conflicts |
| Git hook kit | `pre-commit` and `commit-msg` scripts | Hooks, documentation |

**Done means:** a README, a licence, at least three merged PRs, a passing check and a tagged release.

## Case studies

### 1. Student team of four, two-week deadline
**Problem:** everyone pushes to `main`; work is overwritten.
**Decision:** GitHub Flow, protected `main`, one approval, small PRs.
**Why:** little process, clear safety.

### 2. Mobile app with monthly releases
**Problem:** new features destabilise the release being tested.
**Decision:** `release/*` branches (Git Flow style); only fixes go in, then merge back to `develop`.
**Trade-off:** more merging.

### 3. Web service deploying several times a day
**Problem:** long branches cause painful conflicts.
**Decision:** trunk-based development with feature flags and fast CI.
**Risk:** weak tests let bugs reach users quickly.

### 4. Open-source library
**Problem:** strangers need to contribute safely.
**Decision:** fork and PR, `CONTRIBUTING.md`, CI with read-only permissions, Semantic Versioning.

**Discussion question for each:** what would make you change the decision?

## Professional best practices
- Agree on a workflow and write it down.
- Review within a day; keep PRs small.
- Automate formatting, tests and dependency updates.
- Treat history as documentation.
