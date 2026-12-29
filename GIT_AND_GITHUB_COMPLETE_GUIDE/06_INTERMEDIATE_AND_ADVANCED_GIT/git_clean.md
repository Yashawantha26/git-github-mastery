# git clean
    ## What it does
    Remove untracked files from the working tree.

    ## Syntax and example
    ```bash
    git clean -nd
git clean -fd
    ```

    ## Explanation and usage
    Potentially destructive. Always preview with `-n` first. `-f` is required to actually remove; `-d` includes untracked directories. Ignored files need additional options and care. Back up anything important.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git clean helps us remove untracked files from the working tree.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
