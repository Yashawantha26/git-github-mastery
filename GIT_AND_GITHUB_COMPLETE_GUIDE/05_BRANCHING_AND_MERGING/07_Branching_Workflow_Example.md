# Branching Workflow Example
```bash
git switch main
git pull
git switch -c feature/about-page
# edit files
git add .
git commit -m "Add about page"
git switch main
git merge feature/about-page
git push
```
The feature branch isolates work. The merge integrates it into `main`. In a team, normally open a pull request and receive review before merging. Pull the latest target branch before starting when appropriate.
