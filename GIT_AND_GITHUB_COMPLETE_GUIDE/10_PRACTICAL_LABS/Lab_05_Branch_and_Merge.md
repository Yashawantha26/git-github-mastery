# Lab 05: Branch and merge
    ## Aim
    Branch and merge.
    ## Requirements
    Git installed, VS Code, terminal access and a disposable practice folder. For GitHub labs, a GitHub account and authenticated access are also required.
    ## Concepts learned
    Create an isolated feature branch and merge it.
    ## Step-by-step procedure
    1. Open the practice project in VS Code.
    2. Read the commands below and replace placeholders such as `USERNAME` and `REPOSITORY` with your own values.
    3. Run one command at a time and inspect the result.
    4. Record what changed and explain the result in your own words.
    ## Commands
    ```bash
    git switch -c feature/readme-update
# edit README.md
git add README.md
git commit -m "Improve README"
git switch main
git merge feature/readme-update
    ```
    ## Explanation
    Run each command in order. Lines beginning with `#` are comments/instructions, not commands to execute. Edit the indicated file where a step asks you to edit.
    ## Expected result
    `git log --oneline --graph --all` shows the branch history.
    ## Verification
    Run `git status`, inspect the relevant files and use `git log --oneline --graph --all` where history is involved.
    ## Common errors
    Ensure the correct target branch is checked out before merging.
    ## Viva/workshop explanation
    “In this lab, I practised branch and merge and verified the result by checking repository status and history.”
    ## Practice task
    Repeat the lab with a different file or branch name. Predict the result before running each command.
