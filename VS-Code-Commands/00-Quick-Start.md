# 00 — Quick Start

## 1. Open VS Code and a folder
- Start **Visual Studio Code** from the Start menu.
- Choose **File → Open Folder…**, select or create a project folder, and trust it only if you recognise its source.
- Open the integrated terminal with **Ctrl + `** (backtick), or choose **Terminal → New Terminal**.

## 2. Know which shell is active
The terminal prompt and profile selector show the shell. Typical commands:

| Task | PowerShell | CMD | Git Bash |
|---|---|---|---|
| Current directory | `Get-Location` / `pwd` | `cd` | `pwd` |
| List files | `Get-ChildItem` / `ls` | `dir` | `ls -la` |
| Clear screen | `Clear-Host` / `cls` | `cls` | `clear` |
| Make folder | `New-Item -ItemType Directory Demo` | `mkdir Demo` | `mkdir Demo` |
| Remove file | `Remove-Item file.txt` | `del file.txt` | `rm file.txt` |

PowerShell accepts many aliases such as `ls`, `cd`, `mkdir`, `cat`, and `rm`, but the underlying behaviour and parameters can differ from Unix tools.

## 3. Create a starter project (PowerShell)
Run these lines one by one from your user profile. If your Desktop is redirected to OneDrive, use the actual Desktop path shown by File Explorer.

```powershell
Set-Location ([Environment]::GetFolderPath('Desktop'))
New-Item -ItemType Directory -Name MyProject
Set-Location .\MyProject
New-Item -ItemType Directory -Name src, assets, docs, tests
New-Item -ItemType Directory -Path .\assets\images -Force
New-Item -ItemType File -Name index.html, style.css, script.js, README.md
code .
```

### What each command does
1. `Set-Location ...Desktop` moves to the current user's Desktop folder.
2. `New-Item ... MyProject` creates the project directory.
3. `Set-Location .\MyProject` enters it.
4. The comma-separated names create four sibling directories.
5. `-Path .\assets\images -Force` creates the nested path and does not fail if it already exists.
6. `-ItemType File` creates the four empty files.
7. `code .` opens the current directory as a VS Code workspace. The `code` command must be on PATH.

> **CMD / Git Bash alternative:** `cd %USERPROFILE%\Desktop` (CMD) or `cd ~/Desktop` (Git Bash), then `mkdir MyProject`, `cd MyProject`, `mkdir src assets docs tests`, `mkdir assets/images`, create files with `type nul > index.html` (CMD) or `touch index.html` (Git Bash), and run `code .`.

## 4. Inspect the result
```powershell
tree /F
```
Illustrative output:
```text
MyProject
├── assets
│   └── images
├── docs
├── src
├── tests
├── index.html
├── README.md
├── script.js
└── style.css
```

## 5. Add a little content
```powershell
Set-Content -Path .\index.html -Value '<!doctype html><html><head><title>My Project</title></head><body><h1>Hello!</h1></body></html>'
Set-Content -Path .\style.css -Value 'body { font-family: Arial, sans-serif; }'
Set-Content -Path .\script.js -Value "console.log('Project ready');"
Get-Content .\index.html
```

## 6. Save and verify
Edit the files in VS Code and press **Ctrl + S**. Verify with `Get-ChildItem` and `tree /F`.

## 7. Next steps
Read [VS Code Basics](01-VS-Code-Basics.md), then [Navigation](02-Navigation-Commands.md) and [Files and Folders](03-File-and-Folder-Commands.md). Do not start with destructive Git commands.
