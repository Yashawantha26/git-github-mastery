# git config
    ## What it does
    Read or set Git configuration values.

    ## Syntax and example
    ```bash
    git config --global user.name "Your Name"
git config --list --show-origin
    ```

    ## Explanation and usage
    Configuration can be system, global or repository-local. Local values take precedence over global values. Do not store credentials in plain-text config.

    ## Common mistakes
    - Running the command in the wrong repository or branch. Check `git status` first.
    - Assuming a command changes the remote when it only changes local state (or vice versa).
    - Using destructive options without checking what will be affected.

    ## Workshop explanation
    “git config helps us read or set Git configuration values.”

    ## Practice
    In a disposable repository, run the example, inspect `git status` and `git log`, and write down what changed.
