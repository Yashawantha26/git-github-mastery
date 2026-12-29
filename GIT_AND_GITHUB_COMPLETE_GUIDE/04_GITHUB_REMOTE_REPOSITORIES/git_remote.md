# git remote
    ## What it does
    Manage named remote repository URLs.

    ## Syntax and example
    ```bash
    git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
    ```

    ## Explanation and usage
    `origin` is a conventional name, not a special keyword. `remote -v` lists fetch/push URLs. `set-url` changes an existing URL; `remove` deletes a remote reference, not the remote repository itself.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git remote helps us manage named remote repository URLs.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
