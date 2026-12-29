# 02 — Navigation Commands

The examples below use PowerShell unless stated otherwise. A path may be absolute (`C:\Users\Asha\Projects`) or relative to the current directory (`.\src`).

| Command | Purpose / syntax | Example | Shell and notes |
|---|---|---|---|
| `pwd` | Prints current directory; `pwd` | `pwd` | PowerShell alias and Git Bash; CMD uses `cd` with no arguments |
| `Get-Location` | PowerShell current path | `Get-Location` | PowerShell canonical cmdlet |
| `cd` | Changes directory; `cd path` | `cd .\MyProject` | PowerShell, CMD, Bash; alias for Set-Location in PowerShell |
| `Set-Location` | Changes PowerShell location | `Set-Location ..` | PowerShell canonical form |
| `cd ..` | Moves up one directory | `cd ..` | All three shells |
| `cd ../..` | Moves up two directories | `cd ../..` | PowerShell, CMD and Bash accept slash separators in many cases; `..\..` is Windows style |
| `cd /` | Root of current drive in CMD/Bash-like contexts | `cd /` | In PowerShell `/` resolves to current drive root; Git Bash `/` is MSYS root, not necessarily Windows drive root |
| `ls` | Lists directory contents | `ls` | PowerShell alias for Get-ChildItem; Git Bash utility; CMD use `dir` |
| `Get-ChildItem` | Lists files and folders | `Get-ChildItem -Force` | PowerShell; `-Force` includes hidden items |
| `dir` | Lists directory contents | `dir` | CMD built-in; PowerShell alias |
| `tree` | Displays folder hierarchy | `tree /F` | Windows tree; `/F` includes files; Bash may need `tree` installed |
| `Clear-Host` | Clears terminal display | `Clear-Host` | PowerShell; alias `cls` |
| `clear` | Clears terminal display | `clear` | Git Bash; PowerShell may resolve alias depending on profile |
| `cls` | Clears terminal display | `cls` | CMD and PowerShell |

## Command format
**Command:** `Set-Location .\src`  
**Purpose:** Change the current directory to `src`.  
**Shell:** PowerShell.  
**Syntax:** `Set-Location <path>`  
**Example:**
```powershell
Set-Location .\src
Get-Location
```
**Explanation:** `.` means current directory and `\src` selects its child folder.  
**Expected output:** The location ends in `\src`.  
**When to use:** Before running a build command from a project subfolder.  
**Important note:** If the folder does not exist, PowerShell reports that the path cannot be found.

## Useful path patterns
```powershell
Set-Location $HOME                 # current user's home directory
Set-Location ..                    # parent directory
Set-Location C:\                   # root of C: drive
Set-Location 'C:\Program Files'   # quote paths containing spaces
Get-Location
Get-ChildItem -Force
```

## CMD equivalents
```bat
cd
cd /d D:\Projects
cd ..
dir
 tree /F
cls
```
`cd /d` changes both drive and directory. Plain `cd D:\Projects` in CMD may display or set the path without switching the active drive; use `/d`.

## Git Bash equivalents
```bash
pwd
cd ~/Projects
cd ..
ls -la
clear
tree -L 3   # if tree is installed
```
