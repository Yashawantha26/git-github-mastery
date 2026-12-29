# git log and git show
    ## What it does
    Inspect commit history and the content/metadata of a commit.

    ## Syntax and example
    ```bash
    git log --oneline --graph --decorate --all
git show HEAD
    ```

    ## Explanation and usage
    `git log` lists commits; `git show` displays a commit and its changes by default. Use `git log -- path` to inspect history for a path.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git log and git show helps us inspect commit history and the content/metadata of a commit.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
