# git fetch
    ## What it does
    Download remote refs and objects without integrating them into the current branch.

    ## Syntax and example
    ```bash
    git fetch origin
git log --oneline HEAD..origin/main
    ```

    ## Explanation and usage
    Fetch updates remote-tracking references such as `origin/main`; it does not merge changes into your current branch. Review before merging or rebasing.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git fetch helps us download remote refs and objects without integrating them into the current branch.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
