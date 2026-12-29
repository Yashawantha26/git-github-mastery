# git merge
    ## What it does
    Integrate another branch into the current branch.

    ## Syntax and example
    ```bash
    git switch main
git merge feature/search
    ```

    ## Explanation and usage
    The current branch receives the merge. Git may fast-forward, create a merge commit, or stop for conflicts. Resolve conflicts, test, stage resolved files and complete the merge.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git merge helps us integrate another branch into the current branch.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
