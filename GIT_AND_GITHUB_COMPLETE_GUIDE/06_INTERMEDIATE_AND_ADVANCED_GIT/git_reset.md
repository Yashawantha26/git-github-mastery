# git reset
    ## What it does
    Move the current branch pointer and optionally update the index and working tree.

    ## Syntax and example
    ```bash
    git reset --soft HEAD~1
git reset --mixed HEAD~1
    ```

    ## Explanation and usage
    `--soft` keeps changes staged; `--mixed` (default) unstages but keeps files; `--hard` resets index and working tree and can destroy uncommitted work. Use `git status` and preserve work before reset. Do not casually rewrite shared history.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git reset helps us move the current branch pointer and optionally update the index and working tree.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
