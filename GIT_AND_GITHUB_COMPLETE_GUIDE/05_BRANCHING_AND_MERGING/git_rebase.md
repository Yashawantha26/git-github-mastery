# git rebase
    ## What it does
    Replay commits onto a new base to create a more linear history.

    ## Syntax and example
    ```bash
    git switch feature/search
git rebase main
    ```

    ## Explanation and usage
    Rebase rewrites commit identities. Avoid rebasing commits that others have based work on unless the team coordinates. Resolve conflicts, then `git rebase --continue`; use `git rebase --abort` to return to the pre-rebase state.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git rebase helps us replay commits onto a new base to create a more linear history.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
