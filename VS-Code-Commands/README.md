# VS Code Commands Handbook — Beginner to Advanced

A practical Windows-first reference for the Visual Studio Code editor, integrated terminals, PowerShell, Command Prompt, Git Bash, programming toolchains, Git and GitHub.

> **Primary environment:** Windows 10/11 + PowerShell. Commands are labelled by shell because PowerShell, CMD and Git Bash are not interchangeable.

## Learning objectives
By completing this handbook, you should be able to navigate a computer from a terminal, create and manage projects, run common programming languages, use VS Code efficiently, maintain source history with Git, and collaborate through GitHub.

## Prerequisites
- A Windows computer and permission to install software.
- Internet access for downloading tools and packages.
- Basic keyboard and file-management skills.
- A GitHub account for remote collaboration (optional for local Git practice).

## Installation requirements
1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install [Git for Windows](https://git-scm.com/download/win) (includes Git Bash).
3. Install the runtimes you need: [Python](https://www.python.org/downloads/), [Node.js LTS](https://nodejs.org/), [JDK](https://adoptium.net/), [PHP](https://www.php.net/), and a C/C++ compiler such as [MSYS2](https://www.msys2.org/) or Visual Studio Build Tools.
4. During installation, enable PATH integration where offered. Restart VS Code after changing PATH.

## Table of contents
| Chapter | Topic |
|---|---|
| [00 Quick Start](00-Quick-Start.md) | First terminal session and project creation |
| [01 VS Code Basics](01-VS-Code-Basics.md) | Editor, folders, terminals and profiles |
| [02 Navigation](02-Navigation-Commands.md) | Paths, directories and navigation |
| [03 Files and Folders](03-File-and-Folder-Commands.md) | Create, read, edit, copy, move, rename and delete |
| [04 Terminal and System](04-Terminal-and-System-Commands.md) | System, network, pipes, redirection and search |
| [05 Programming Commands](05-Programming-Commands.md) | HTML, JavaScript, Python, Java, Node, PHP, C/C++ |
| [06 Git Basics](06-Git-Basics.md) | Local version control |
| [07 GitHub](07-GitHub-Commands.md) | Remotes, authentication and collaboration |
| [08 Advanced Git](08-Advanced-Git.md) | Branching, recovery, tags and conflict handling |
| [09 VS Code Shortcuts](09-VS-Code-Shortcuts.md) | Keyboard reference |
| [10 Errors and Solutions](10-Errors-and-Solutions.md) | Common troubleshooting |
| [11 Practical Workflows](11-Practical-Workflows.md) | End-to-end projects and team workflows |
| [12 Cheat Sheet](12-Complete-Command-Cheat-Sheet.md) | Quick command lookup |
| [13 Practice Questions](13-Practice-Questions.md) | Exercises and self-check |
| [Dangerous Commands](DANGEROUS-COMMANDS.md) | Destructive operations and safety |
| [Glossary](GLOSSARY.md) | Key terminology |

## Beginner-to-advanced learning path
1. Read Quick Start and VS Code Basics.
2. Practise navigation and file operations in a disposable folder.
3. Learn one programming runtime and run a small program.
4. Learn Git locally before connecting GitHub.
5. Practise branches, merges and recovery on a test repository.
6. Complete the practical workflows and practice questions.

## How to use this handbook
- Copy one command at a time; first read its shell label.
- Replace sample names and paths with your own values.
- Expected output is illustrative; versions, prompt text and file listings vary.
- Use `Get-Help CommandName -Examples` in PowerShell for local examples.
- If a command fails, read the error chapter before trying random fixes.

## Important safety warnings
- Practise in a test directory, not in `C:\Windows`, your home directory, or a production project.
- Inspect the current path with `Get-Location` and list files with `Get-ChildItem` before deleting or moving anything.
- `Remove-Item -Recurse -Force`, `git reset --hard`, and `git clean -fd` can permanently discard work. See [Dangerous Commands](DANGEROUS-COMMANDS.md).
- Never put passwords, personal access tokens, private SSH keys, `.env` secrets or credentials in source control.
- A command shown for PowerShell is not automatically valid in CMD or Git Bash.

---
**Version:** 1.0 · **Platform focus:** Windows PowerShell · **Use:** Learning and reference
