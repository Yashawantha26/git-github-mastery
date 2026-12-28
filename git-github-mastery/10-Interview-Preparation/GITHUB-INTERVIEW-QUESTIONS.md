# 50 GitHub Interview Questions and Answers

[← Git questions](GIT-INTERVIEW-QUESTIONS.md) · [Module 10](README.md) · [Home](../README.md)

1. **What is GitHub?** A platform for hosting Git repositories and collaborating.
2. **Git vs GitHub?** Version control tool vs hosted service.
3. **Public vs private repository?** Visible to everyone vs only to permitted people.
4. **What is a README?** The repository's introduction page.
5. **What is a fork?** A copy of a repository under another account, linked to the original.
6. **Fork vs clone?** Server-side copy vs local copy.
7. **What is `upstream` for a fork?** Conventionally, the remote for the original repository.
8. **How do you sync a fork?** Use **Sync fork**, or fetch upstream, merge and push.
9. **What is a pull request?** A proposal to merge changes with review.
10. **What are base and head?** Target branch and source branch.
11. **What is a draft PR?** One marked not ready to merge.
12. **How does a PR update?** Push more commits to its head branch.
13. **What merge methods exist?** Merge commit, squash, rebase.
14. **How can a PR close an issue?** Use a keyword such as `Closes #7`; it applies when merged into the default branch.
15. **What is an issue?** A tracked bug, task or request.
16. **What are labels?** Tags that categorise issues and PRs.
17. **What is a milestone?** A group of issues and PRs with progress and optional due date.
18. **What are GitHub Projects?** Tables, boards and roadmaps for planning.
19. **What are Discussions?** Forum-style conversations.
20. **What is a code review?** Examination of changes before merge.
21. **Review outcomes?** Comment, approve, request changes.
22. **What is CODEOWNERS?** A file that assigns reviewers by path.
23. **What is branch protection?** Rules that restrict changes to branches.
24. **Name common rules.** Require PRs, approvals, status checks; block force pushes.
25. **What are rulesets?** Layerable rules for branches and tags.
26. **What is GitHub Actions?** Event-driven automation and CI/CD.
27. **Where do workflows live?** `.github/workflows/`.
28. **What triggers a workflow?** Events such as `push`, `pull_request`, `schedule`, `workflow_dispatch`.
29. **Job vs step?** A job runs on a runner; steps run in order inside it.
30. **Do jobs run in parallel?** By default yes; `needs` adds dependencies.
31. **What is a runner?** A GitHub-hosted or self-hosted machine.
32. **What is `GITHUB_TOKEN`?** A temporary token created for a workflow run.
33. **Where do you keep workflow secrets?** Encrypted repository, environment or organisation secrets.
34. **What are environments?** Deployment targets with their own secrets and rules.
35. **What is GitHub Pages?** Static site hosting from a repository.
36. **Can Pages run a server-side app?** No.
37. **What is a release?** Notes and files attached to a tag.
38. **Tag vs release?** A Git reference vs a GitHub feature built on it.
39. **What is the Wiki?** Separate documentation pages stored in Git.
40. **What is Dependabot?** Alerts and update PRs for dependencies.
41. **What is secret scanning?** Detection of known credential formats.
42. **What is push protection?** Blocking pushes containing detected secrets.
43. **What is 2FA?** A second factor at sign-in.
44. **HTTPS vs SSH?** Token or credential manager vs key pair.
45. **What is a fine-grained PAT?** A token limited to selected resources and permissions.
46. **What is a deploy key?** An SSH key that grants access to a single repository.
47. **What are collaborator roles in organisations?** Read, Triage, Write, Maintain, Admin.
48. **What is an organisation?** A shared account with teams and permissions.
49. **What is GitHub CLI?** `gh`, for working with GitHub from a terminal.
50. **How do you make a repository open source?** Make it public and add an open-source licence.
