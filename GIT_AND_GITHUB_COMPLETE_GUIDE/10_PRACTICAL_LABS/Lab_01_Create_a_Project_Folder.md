# Lab 01: Create a project folder
    ## Aim
    Create a project folder.
    ## Requirements
    Git installed, VS Code, terminal access and a disposable practice folder. For GitHub labs, a GitHub account and authenticated access are also required.
    ## Concepts learned
    Create a folder and starter files from the VS Code terminal.
    ## Step-by-step procedure
    1. Open the practice project in VS Code.
    2. Read the commands below and replace placeholders such as `USERNAME` and `REPOSITORY` with your own values.
    3. Run one command at a time and inspect the result.
    4. Record what changed and explain the result in your own words.
    ## Commands
    ```bash
    mkdir git-lab
cd git-lab
mkdir src docs
touch README.md src/app.py
    ```
    ## Explanation
    Run each command in order. Lines beginning with `#` are comments/instructions, not commands to execute. Edit the indicated file where a step asks you to edit.
    ## Expected result
    Verify the tree with `find . -maxdepth 3 -print` (Bash) or `Get-ChildItem -Recurse` (PowerShell).
    ## Verification
    Run `git status`, inspect the relevant files and use `git log --oneline --graph --all` where history is involved.
    ## Common errors
    If `touch` fails in PowerShell, use `New-Item -ItemType File README.md,src/app.py`.
    ## Viva/workshop explanation
    “In this lab, I practised create a project folder and verified the result by checking repository status and history.”
    ## Practice task
    Repeat the lab with a different file or branch name. Predict the result before running each command.
