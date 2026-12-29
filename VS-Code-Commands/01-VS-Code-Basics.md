# 01 — VS Code Basics

## What is VS Code?
Visual Studio Code is a source-code editor. It provides editing, IntelliSense, debugging, source control integration, extensions, workspace settings and an integrated terminal. It is not itself a compiler or runtime: Python, Java, Node.js, PHP and C/C++ toolchains must be installed separately.

## Integrated terminal
The integrated terminal is a shell session displayed inside the editor. It runs commands in the selected working directory. Opening a terminal does not automatically install tools or change the shell's rules.

## Open a project
- **File → Open Folder…**: opens a folder as the workspace.
- **File → Open Recent**: reopens a recent workspace.
- Terminal: `code .` opens the current directory; `code path\to\folder` opens another folder.
- `code -n .` opens the folder in a new window; `code -r .` reuses the last active window (CLI options may vary by installation).

## Open a terminal
- `Ctrl + `` toggles the integrated terminal.
- **Terminal → New Terminal** creates a terminal.
- Use the dropdown beside the plus button to select a profile.
- **Terminal → Select Default Profile** chooses the profile for future terminals.

## PowerShell, CMD and Git Bash
| Shell | Strengths | Notes |
|---|---|---|
| PowerShell | Windows administration, objects, scripting, rich cmdlets | Primary shell in this guide; commands such as `Get-ChildItem` and `Copy-Item` |
| Command Prompt (CMD) | Traditional Windows batch commands and compatibility | Uses `dir`, `copy`, `move`, `del`; variables use `%NAME%` |
| Git Bash | Bash-like Unix environment plus Git | Uses `ls`, `cp`, `mv`, `rm`, `$HOME`; Windows paths may appear as `/c/Users/...` |

To choose: click the terminal profile dropdown → **Select Default Profile** → choose PowerShell, Command Prompt or Git Bash. If a profile is missing, install the corresponding application and restart VS Code.

## Create and edit files
- Explorer icon → New File / New Folder.
- Click a file to open it; edit in the editor.
- `Ctrl + S` saves; `Ctrl + Shift + S` opens Save As.
- Delete or rename from Explorer's context menu.
- Unsaved changes show a dot on the tab.

## Extensions
Install only extensions you need, preferably from verified publishers. Common categories include language support, formatters, linters, themes and Live Server. An extension does not replace the language runtime.

## Workspace tips
- Open the project root, not only an individual source file, so relative paths, Git and project settings work correctly.
- Keep generated dependencies (`node_modules`, virtual environments) and secrets out of Git using `.gitignore`.
- Use **Help → Keyboard Shortcuts Reference** to check shortcuts for your operating system and custom keybindings.
