# git branch
    ## What it does
    List, create or delete local branches.

    ## Syntax and example
    ```bash
    git branch
git branch feature/profile
git branch -d feature/profile
    ```

    ## Explanation and usage
    Creating a branch does not switch to it. `-d` safely refuses to delete an unmerged branch in common cases; `-D` forces deletion and may discard the branch reference. Confirm you no longer need it.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git branch helps us list, create or delete local branches.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
