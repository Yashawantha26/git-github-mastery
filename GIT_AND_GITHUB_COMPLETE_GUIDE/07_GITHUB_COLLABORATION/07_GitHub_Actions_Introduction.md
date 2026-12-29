# GitHub Actions Introduction
GitHub Actions automates workflows such as tests, builds and deployment. A workflow is YAML stored under `.github/workflows/`.

Example minimal workflow:
```yaml
name: Basic check
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Show repository files
        run: ls
```
This checks out the repository and lists files. Pin and review third-party actions, use least-privilege permissions, and store secrets in GitHub's supported secret store—not in YAML or source code.
