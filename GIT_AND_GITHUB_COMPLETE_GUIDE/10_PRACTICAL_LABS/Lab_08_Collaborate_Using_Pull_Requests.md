# Lab 08: Collaborate using pull requests
    ## Aim
    Collaborate using pull requests.
    ## Requirements
    Git installed, VS Code, terminal access and a disposable practice folder. For GitHub labs, a GitHub account and authenticated access are also required.
    ## Concepts learned
    Practice a review-based contribution workflow.
    ## Step-by-step procedure
    1. Open the practice project in VS Code.
    2. Read the commands below and replace placeholders such as `USERNAME` and `REPOSITORY` with your own values.
    3. Run one command at a time and inspect the result.
    4. Record what changed and explain the result in your own words.
    ## Commands
    ```bash
    git switch -c feature/contribution
git add .
git commit -m "Add contribution"
git push -u origin feature/contribution
    ```
    ## Explanation
    Run each command in order. Lines beginning with `#` are comments/instructions, not commands to execute. Edit the indicated file where a step asks you to edit.
    ## Expected result
    Open a pull request on GitHub and request review from a collaborator.
    ## Verification
    Run `git status`, inspect the relevant files and use `git log --oneline --graph --all` where history is involved.
    ## Common errors
    Make sure the branch is pushed and the PR targets the correct base branch.
    ## Viva/workshop explanation
    “In this lab, I practised collaborate using pull requests and verified the result by checking repository status and history.”
    ## Practice task
    Repeat the lab with a different file or branch name. Predict the result before running each command.
