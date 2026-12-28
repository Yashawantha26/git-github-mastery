# Developer Scenarios and Command Challenges

[← Exercises](EXERCISES.md) · [Module 10](README.md) · [Home](../README.md)

## Real-world scenarios

**1. Urgent bug while your feature is half done.**
`git stash push -u`, `git switch main`, `git pull`, `git switch -c hotfix/x`, fix, open a PR, return and `git stash pop`.

**2. Committed to `main` instead of a branch (not pushed, clean tree).**
`git branch feature/x`, `git reset --hard origin/main`, `git switch feature/x`. First check that `origin/main..main` contains only the commits you want to move.

**3. A bad commit is already on `main`.**
`git revert <hash>` through a PR.

**4. Push rejected.**
`git pull --rebase`, resolve, test, push.

**5. A teammate force pushed and your commits seem gone.**
They are still in your clone. Find them with `git reflog`, make a branch, then cherry-pick onto the new tip.

**6. You committed an API key.**
Revoke it, then follow [Module 08](../08-Git-Security/README.md).

**7. Release needs only one fix from `develop`.**
`git cherry-pick -x <hash>` on the release branch.

**8. The app broke sometime this month.**
`git bisect` with a test.

**9. A huge file blocks your push.**
If it is in the last commit: `git rm --cached big.zip`, `git commit --amend`. If older, rewrite those unpublished commits.

**10. Your PR has conflicts.**
`git fetch`, `git merge origin/main` (or rebase your own branch), resolve, test, push.

## Command challenges
Write your answer before opening the solution.

| # | Challenge |
|---|---|
| 1 | Undo the last commit but keep changes staged |
| 2 | Show commits on `feature` that are not on `main` |
| 3 | List files changed in the last commit |
| 4 | Delete a remote branch `old` |
| 5 | Find commits whose message mentions "login" |
| 6 | Restore a deleted, uncommitted `a.txt` |
| 7 | Show who committed most |
| 8 | Copy `config.js` from branch `dev` |
| 9 | Show the current branch name only |
| 10 | Undo a merge that is in progress |

<details>
<summary>Solutions</summary>

1. `git reset --soft HEAD~1`
2. `git log main..feature --oneline`
3. `git show --stat HEAD`
4. `git push origin --delete old`
5. `git log --grep=login -i`
6. `git restore a.txt` (if the deletion is staged: `git restore --staged --worktree a.txt`)
7. `git shortlog -sn HEAD`
8. `git restore --source=dev -- config.js`
9. `git branch --show-current`
10. `git merge --abort`

</details>
