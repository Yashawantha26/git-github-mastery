# git tag
    ## What it does
    Create or inspect named references to specific commits, often for releases.

    ## Syntax and example
    ```bash
    git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
    ```

    ## Explanation and usage
    Tags are not pushed automatically with an ordinary branch push. Share tags with `git push origin --tags` or a specific tag. Avoid moving published release tags without coordination.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git tag helps us create or inspect named references to specific commits, often for releases.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
