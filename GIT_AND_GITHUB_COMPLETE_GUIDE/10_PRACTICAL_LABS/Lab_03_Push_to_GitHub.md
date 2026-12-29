# Lab 03: Push to GitHub
    ## Aim
    Push to GitHub.
    ## Requirements
    Git installed, VS Code, terminal access and a disposable practice folder. For GitHub labs, a GitHub account and authenticated access are also required.
    ## Concepts learned
    Publish the local repository to an empty GitHub repository.
    ## Step-by-step procedure
    1. Open the practice project in VS Code.
    2. Read the commands below and replace placeholders such as `USERNAME` and `REPOSITORY` with your own values.
    3. Run one command at a time and inspect the result.
    4. Record what changed and explain the result in your own words.
    ## Commands
    ```bash
    git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
    ```
    ## Explanation
    Run each command in order. Lines beginning with `#` are comments/instructions, not commands to execute. Edit the indicated file where a step asks you to edit.
    ## Expected result
    Open the GitHub repository page and verify the commit and files.
    ## Verification
    Run `git status`, inspect the relevant files and use `git log --oneline --graph --all` where history is involved.
    ## Common errors
    Check remote URL and authentication. If push is rejected, inspect remote history; do not force push blindly.
    ## Viva/workshop explanation
    “In this lab, I practised push to github and verified the result by checking repository status and history.”
    ## Practice task
    Repeat the lab with a different file or branch name. Predict the result before running each command.
