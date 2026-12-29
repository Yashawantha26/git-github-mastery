# git cherry-pick
    ## What it does
    Apply the change introduced by an existing commit onto the current branch.

    ## Syntax and example
    ```bash
    git switch main
git cherry-pick <commit-hash>
    ```

    ## Explanation and usage
    Creates a new commit with the selected change. It can conflict. Use `git cherry-pick --continue` after resolving, or `--abort` to stop.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git cherry-pick helps us apply the change introduced by an existing commit onto the current branch.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
