# git bisect
    ## What it does
    Find the commit that introduced a bug using binary search across history.

    ## Syntax and example
    ```bash
    git bisect start
git bisect bad
git bisect good <known-good-commit>
    ```

    ## Explanation and usage
    Test each revision and mark it `good` or `bad`; Git narrows the range. Finish with `git bisect reset`. Use a repeatable test to avoid misleading results.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git bisect helps us find the commit that introduced a bug using binary search across history.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
