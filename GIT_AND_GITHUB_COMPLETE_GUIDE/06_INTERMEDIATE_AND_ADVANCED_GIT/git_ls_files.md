# git ls-files
    ## What it does
    List files known to Git's index.

    ## Syntax and example
    ```bash
    git ls-files
git ls-files --stage
    ```

    ## Explanation and usage
    Useful for checking tracked paths. Untracked files do not appear unless other options are used.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git ls-files helps us list files known to Git's index.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
