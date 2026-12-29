# Module 09: Git for Real-World Development

[← Security](../08-Git-Security/README.md) · [Home](../README.md) · [Next: Interview Preparation →](../10-Interview-Preparation/README.md)

## Introduction
The Git commands stay the same in every language. What changes is **what you ignore** and **how you build and deploy**.

## Learning objectives
- Set up `.gitignore` for common stacks.
- Use Git from VS Code and GitHub Desktop.
- Deploy with Vercel and add basic CI.

## Detailed explanations

**General rule:** commit source code, configuration templates and lock files. Do not commit dependencies, build output, secrets or local databases.

### HTML, CSS and JavaScript
```gitignore
node_modules/
dist/
.env
.DS_Store
Thumbs.db
```

### React
```gitignore
node_modules/
dist/
build/
coverage/
.env
.env.*.local
```
Commit `package.json` and the lock file. Create a project with `npm create vite@latest my-app -- --template react`.

### Next.js
```gitignore
node_modules/
.next/
out/
.vercel
.env*.local
.env
next-env.d.ts
```
`npx create-next-app@latest` generates a suitable file; keep it.

### Python
```gitignore
__pycache__/
*.py[cod]
.venv/
venv/
.pytest_cache/
.env
```
```bash
python -m venv .venv
pip freeze > requirements.txt
```

### Java
```gitignore
*.class
target/
build/
.gradle/
.idea/
```
Keep the Maven or Gradle **wrapper** files, including `gradle-wrapper.jar`, so others can build.

### PHP
```gitignore
vendor/
.env
storage/*.log
```
Commit `composer.json` and `composer.lock`.

### MySQL projects
Version the **schema and migrations**, not the database files or production dumps.
```text
db/
  migrations/001_create_users.sql
  migrations/002_add_email_index.sql
  seed.sample.sql      # fake data only
```
```bash
mysqldump --no-data -u USER -p DBNAME > db/schema.sql
```
Do not edit a migration that others have already applied; add a new one.

### VS Code
Open the **Source Control** view (`Ctrl+Shift+G`). Stage with **+**, type a message, commit, then **Sync** or **Push**. The branch name in the status bar switches branches. Conflicted files offer **Accept Current / Incoming / Both** and a merge editor.

### GitHub Desktop
A graphical client for Windows and macOS. **File → Add local repository**, review changes, write a summary, **Commit**, **Push origin**. Use **Current Branch** to create branches and **Create Pull Request** to open one.

### Vercel deployment
1. Push the project to GitHub.
2. In Vercel, import the repository and check the detected framework.
3. Add environment variables in the project settings.
4. Deploy.

With the Git integration, pushes to the production branch (normally `main`) deploy to production, and other branches and PRs get preview URLs.

### GitHub Actions CI/CD
**CI** builds and tests each change. **CD** delivers or deploys it.

Node.js:
```yaml
name: Node CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build --if-present
```

Python:
```yaml
name: Python CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt pytest
      - run: python -m pytest
```
Action versions move on; check each action's repository for the current major version.

## Important terminology

| Term | Meaning |
|---|---|
| Lock file | Exact dependency versions |
| Artifact | Output of a build |
| Migration | Versioned database change |
| Preview deployment | Temporary site for a branch or PR |

## Commands and syntax

| Task | Syntax |
|---|---|
| Stage and review | `git add . && git diff --staged --stat` |
| Stop tracking a folder | `git rm -r --cached <folder>` |
| Keep an empty folder | add a `.gitkeep` file |
| Track large files | `git lfs track "*.psd"` (Git LFS) |

## Examples
```bash
git rm -r --cached node_modules
echo "node_modules/" >> .gitignore
git add .gitignore && git commit -m "chore: stop tracking dependencies"
```

## Practical demonstration
Complete [Project 09](../Practical-Projects/PROJECT-09-GitHub-Actions.md).

## Common errors

| Problem | Fix |
|---|---|
| `node_modules` committed | Remove with `--cached` as above |
| File over 100 MB rejected | Remove from the commit; use Git LFS |
| `npm ci` fails in CI | Commit an up-to-date `package-lock.json` |
| Works locally, fails on deploy | Check environment variables and file-name letter case |

## Best practices
- Add the ignore file first.
- Commit lock files.
- Test in CI before deploying.

## Interview questions
1. **Should `node_modules` be committed?** Normally no; it is reproducible.
2. **How do you version a database?** Migration scripts.
3. **CI vs CD?** Verify changes vs deliver them.
4. **What is Git LFS?** Stores large files outside normal history, leaving pointers.

## Module summary
Ignore generated and secret files, commit what is needed to rebuild, and automate checks.

## Practice exercises
1. Write a `.gitignore` for a stack you use.
2. Resolve a conflict in VS Code.
3. Deploy a small site and open a PR to see a preview.
4. Add CI to a project.

---
[← Security](../08-Git-Security/README.md) · [Home](../README.md) · [Next: Interview Preparation →](../10-Interview-Preparation/README.md)
