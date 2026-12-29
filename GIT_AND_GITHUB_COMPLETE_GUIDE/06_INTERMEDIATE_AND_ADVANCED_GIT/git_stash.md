# git stash
    ## What it does
    Temporarily save tracked working-tree and staged changes so you can switch context.

    ## Syntax and example
    ```bash
    git stash push -m "WIP search form"
git stash list
git stash pop
    ```

    ## Explanation and usage
    Untracked files are not included by default; `-u` includes them. `pop` applies and removes the stash if successful; `apply` keeps it. Verify changes after applying.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git stash helps us temporarily save tracked working-tree and staged changes so you can switch context.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
