# git add
    ## What it does
    Stage selected changes for the next commit.

    ## Syntax and example
    ```bash
    git add README.md
git add src/
    ```

    ## Explanation and usage
    `git add -A` stages additions, modifications and deletions throughout the working tree. `git add .` stages changes under the current directory. Inspect with `git diff --cached`. Staging is not committing.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git add helps us stage selected changes for the next commit.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
