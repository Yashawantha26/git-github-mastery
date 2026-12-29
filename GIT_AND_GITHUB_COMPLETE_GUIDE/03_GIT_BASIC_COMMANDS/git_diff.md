# git diff
    ## What it does
    Compare working-tree changes with the index, or compare other revisions.

    ## Syntax and example
    ```bash
    git diff
git diff --staged
git diff HEAD~1 HEAD
    ```

    ## Explanation and usage
    Plain `git diff` shows unstaged changes. `--staged` (also `--cached`) shows staged changes. It does not modify content.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git diff helps us compare working-tree changes with the index, or compare other revisions.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
