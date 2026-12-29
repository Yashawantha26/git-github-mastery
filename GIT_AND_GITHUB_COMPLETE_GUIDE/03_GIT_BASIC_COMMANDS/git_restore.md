# git restore
    ## What it does
    Restore working-tree files or unstage changes using the index.

    ## Syntax and example
    ```bash
    git restore --staged README.md
git restore README.md
    ```

    ## Explanation and usage
    The first command unstages the file while keeping working-tree content. The second discards unstaged edits by restoring from the index; this can lose work. Inspect status and diff first. For a committed change, consider `git revert`.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git restore helps us restore working-tree files or unstage changes using the index.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
