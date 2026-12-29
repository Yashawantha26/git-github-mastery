# Repository and Remote
A **local repository** stores Git history on your computer. A **remote** is a named reference to another repository, commonly hosted on GitHub. `origin` is only a conventional remote name.

```bash
git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```
A remote URL may use HTTPS or SSH. Confirm the URL before pushing; a wrong remote can send code to the wrong repository.
