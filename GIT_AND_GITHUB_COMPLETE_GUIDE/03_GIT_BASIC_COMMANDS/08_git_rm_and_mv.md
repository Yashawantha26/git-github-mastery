# git rm and git mv
    ## What it does
    Remove or move/rename tracked files while recording the change for the next commit.

    ## Syntax and example
    ```bash
    git rm old.txt
git mv draft.md README.md
    ```

    ## Explanation and usage
    These commands update the working tree and stage the deletion or rename-like change. `git rm --cached file` removes it from tracking but leaves the local file. Check `.gitignore` before accidentally tracking generated files.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git rm and git mv helps us remove or move/rename tracked files while recording the change for the next commit.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
