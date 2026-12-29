# Lab 06: Resolve a merge conflict
    ## Aim
    Resolve a merge conflict.
    ## Requirements
    Git installed, VS Code, terminal access and a disposable practice folder. For GitHub labs, a GitHub account and authenticated access are also required.
    ## Concepts learned
    Create conflicting edits in two branches and resolve them.
    ## Step-by-step procedure
    1. Open the practice project in VS Code.
    2. Read the commands below and replace placeholders such as `USERNAME` and `REPOSITORY` with your own values.
    3. Run one command at a time and inspect the result.
    4. Record what changed and explain the result in your own words.
    ## Commands
    ```bash
    git switch -c feature-one
# edit the same line and commit
git switch main
# edit that line differently and commit
git merge feature-one
    ```
    ## Explanation
    Run each command in order. Lines beginning with `#` are comments/instructions, not commands to execute. Edit the indicated file where a step asks you to edit.
    ## Expected result
    Resolve conflict markers, save, stage and complete the merge.
    ## Verification
    Run `git status`, inspect the relevant files and use `git log --oneline --graph --all` where history is involved.
    ## Common errors
    Read both versions; do not blindly select current/incoming.
    ## Viva/workshop explanation
    “In this lab, I practised resolve a merge conflict and verified the result by checking repository status and history.”
    ## Practice task
    Repeat the lab with a different file or branch name. Predict the result before running each command.
