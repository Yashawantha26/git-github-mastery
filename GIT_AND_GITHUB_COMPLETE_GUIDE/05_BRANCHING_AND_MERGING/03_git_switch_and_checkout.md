# git switch and git checkout
    ## What it does
    Switch branches or create and switch to a branch. `checkout` is older and has multiple roles.

    ## Syntax and example
    ```bash
    git switch main
git switch -c feature/search
git checkout main
    ```

    ## Explanation and usage
    Prefer `switch` for branch navigation and `restore` for restoring files. `checkout` remains supported and can switch branches or restore paths, which can be confusing. Do not switch away with uncommitted changes unless Git can safely carry them.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git switch and git checkout helps us switch branches or create and switch to a branch. `checkout` is older and has multiple roles.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
