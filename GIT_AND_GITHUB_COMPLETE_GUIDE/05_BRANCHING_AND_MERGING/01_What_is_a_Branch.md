# What Is a Branch?
A branch is a movable name pointing to a commit, allowing work to progress independently. The default branch is often `main`, but repositories can use another name.

```bash
git switch -c feature/contact-page
```
This creates and switches to the new branch. Commit related work there, then merge it into the target branch after review and tests. Branches are lightweight references, not separate full copies of the project.
