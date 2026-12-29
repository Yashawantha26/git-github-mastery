# Git Terminology
    ## Definition
    A repository stores project history. A commit is a recorded snapshot identified by a hash. HEAD usually names the current commit or the branch reference currently checked out. A branch is a movable name for a line of development. A remote is a named reference to another repository; `origin` is a conventional default name.

    ## Simple analogy
    Clone downloads a repository; fork creates your own GitHub-side copy; push sends local commits; fetch downloads remote updates; pull fetches and integrates them. Upstream can mean a tracking branch or the original project in a fork workflow. A merge combines histories. A conflict needs human resolution. A tag names a specific point, often a release. A pull request proposes changes for review and merging on platforms such as GitHub.

    ## Example
    ```bash
    git clone URL
git switch -c feature/login
git push -u origin feature/login
    ```

    ## Important details
    A pull request is a GitHub collaboration feature, not a core Git command.

    ## Explain it in a workshop
    “Git Terminology is part of the foundation of Git. It helps us understand how project changes are recorded and shared.”
    ## Related reading
    - [Start Here](../START_HERE.md)
    - [Git command cheat sheet](../12_QUICK_REFERENCES/01_All_Git_Commands_Cheat_Sheet.md)
