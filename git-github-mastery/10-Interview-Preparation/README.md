# Module 10: Interview and Practical Preparation

[← Real-World Development](../09-Real-World-Development/README.md) · [Home](../README.md)

## Introduction
Interviewers look for understanding and judgement, not memorised flags. Practise explaining **what**, **why** and **what could go wrong**.

## Learning objectives
- Answer common Git and GitHub questions.
- Solve practical scenarios.
- Demonstrate professional habits.

## Contents

| File | What is inside |
|---|---|
| [Git interview questions](GIT-INTERVIEW-QUESTIONS.md) | 100 questions with answers |
| [GitHub interview questions](GITHUB-INTERVIEW-QUESTIONS.md) | 50 questions with answers |
| [Practical exercises](EXERCISES.md) | 50 exercises |
| [Scenarios and challenges](SCENARIOS-AND-CHALLENGES.md) | Developer scenarios and command challenges |
| [Mini projects and case studies](MINI-PROJECTS-AND-CASE-STUDIES.md) | Portfolio work and workflow analysis |
| [Common errors](../Troubleshooting/COMMON-ERRORS.md) | Errors and solutions |

## Detailed explanations: how to answer
1. Give the one-line definition.
2. Add when you would use it.
3. Mention the risk or alternative.

**Example:** "`git revert` adds a commit that undoes another. I use it on shared branches because, unlike `reset`, it does not rewrite history."

## Important terminology
Be able to define: commit, index, HEAD, branch, remote, upstream, merge base, fast-forward, detached HEAD, reflog.

## Commands and syntax
Know these without notes: `status`, `add`, `commit -m`, `log --oneline --graph`, `switch -c`, `merge`, `rebase`, `fetch`, `pull`, `push -u`, `stash`, `revert`, `reset`, `reflog`. See the [cheat sheet](../Command-Reference/COMMANDS-CHEATSHEET.md).

## Examples
**Q:** "You committed to the wrong branch." **A:** "If it is not pushed, I create a branch at the commit or cherry-pick it to the right one, then reset the wrong branch after checking my working tree is clean."

## Practical demonstration
Record yourself solving Challenge 1 in [Scenarios](SCENARIOS-AND-CHALLENGES.md) and narrate each command.

## Common errors in interviews

| Mistake | Better |
|---|---|
| "Git and GitHub are the same" | Explain tool vs platform |
| Suggesting `push --force` freely | Mention `--force-with-lease` and shared-branch risk |
| Guessing | Say how you would check: `git help`, `git status`, documentation |

## Best practices for professional developers
- Small, reviewed, tested changes.
- Meaningful messages.
- No secrets in history.
- Never rewrite shared history without agreement.
- Leave the repository clearer than you found it.

## Interview questions
Start with: What is a commit? What is the difference between merge and rebase? How do you undo a pushed commit? Then work through the two question files.

## Module summary
Understand the model (snapshots and pointers) and most answers follow from it.

## Practice exercises
Complete all [50 exercises](EXERCISES.md).

---
[← Real-World Development](../09-Real-World-Development/README.md) · [Home](../README.md)
