# 03 — File and Folder Commands

**Practise in a disposable folder.** PowerShell is primary; alternatives are labelled.

## Create files and folders

| Task | PowerShell | CMD | Git Bash |
|---|---|---|---|
| One folder | `New-Item -ItemType Directory Demo` | `mkdir Demo` | `mkdir Demo` |
| Multiple folders | `New-Item -ItemType Directory src,docs,tests` | `mkdir src docs tests` | `mkdir -p src docs tests` |
| Nested folders | `New-Item -ItemType Directory .\assets\images -Force` | `mkdir assets\images` | `mkdir -p assets/images` |
| One empty file | `New-Item -ItemType File notes.txt` | `type nul > notes.txt` | `touch notes.txt` |
| Ten files | `1..10 | ForEach-Object { New-Item -ItemType File "file$_.txt" }` | `for /L %i in (1,1,10) do type nul > file%i.txt` | `touch file{1..10}.txt` |

**Command:** `New-Item -ItemType File -Name index.html`  
**Purpose:** Creates an empty file.  
**Shell:** PowerShell.  
**Syntax:** `New-Item -ItemType File -Name <filename>`  
**Example:**
```powershell
New-Item -ItemType File -Name index.html
```
**Explanation:** `-ItemType File` selects a file rather than a directory.  
**Expected output:** A file information object showing `index.html`.  
**When to use:** Creating a starter page before editing it in VS Code.  
**Important note:** If the file already exists, use `-Force` only when you understand its overwrite behaviour; prefer checking first.

## Add, replace and read content
```powershell
Set-Content -Path .\README.md -Value '# My Project'   # replace file contents
Add-Content -Path .\README.md -Value 'A practice project.' # append a line
Get-Content .\README.md                              # read text
'Hello from PowerShell' | Set-Content hello.txt       # write via pipeline
echo 'Another line'                                   # print to terminal
```
- `Set-Content` replaces existing content.
- `Add-Content` appends content.
- `Get-Content` reads content; large files can be streamed with `Get-Content -Wait`.
- PowerShell `echo` is an alias for `Write-Output`; it is not identical to Bash `echo` in all edge cases.
- CMD `type file.txt` displays a file; Bash `cat file.txt` displays it.

## Open files and folders in VS Code
```powershell
code .                 # current folder
code .\index.html     # one file
code ..\OtherProject  # another folder
code -n .              # new VS Code window
```
If `code` is not recognised, use VS Code's Command Palette and run **Shell Command: Install 'code' command in PATH** where available, or rerun the Windows installer with PATH integration, then restart the terminal.

## Copy, move and rename
| Operation | PowerShell | CMD | Git Bash |
|---|---|---|---|
| Copy file | `Copy-Item a.txt b.txt` | `copy a.txt b.txt` | `cp a.txt b.txt` |
| Copy folder recursively | `Copy-Item src backup -Recurse` | `xcopy src backup /E /I` | `cp -r src backup` |
| Move file/folder | `Move-Item a.txt .\docs\` | `move a.txt docs\` | `mv a.txt docs/` |
| Rename | `Rename-Item old.txt new.txt` | `ren old.txt new.txt` | `mv old.txt new.txt` |

**Command:** `Copy-Item .\src .\src-backup -Recurse`  
**Purpose:** Copies a directory and its contents.  
**Shell:** PowerShell.  
**Syntax:** `Copy-Item <source> <destination> -Recurse`  
**Example:** shown above.  
**Explanation:** `-Recurse` includes child files and directories.  
**Expected output:** Usually no output unless `-PassThru` is used; verify with `Get-ChildItem .\src-backup`.  
**When to use:** Making a local copy before a risky refactor.  
**Important note:** Destination and overwrite behaviour matter; inspect both paths first.

## Delete — read before running
| Task | PowerShell | CMD | Git Bash |
|---|---|---|---|
| Delete file | `Remove-Item .\old.txt` | `del old.txt` | `rm old.txt` |
| Delete empty folder | `Remove-Item .\empty -Force` | `rmdir empty` | `rmdir empty` |
| Delete folder with contents | `Remove-Item .\old -Recurse` | `rmdir /S old` | `rm -r old` |
| Force recursive delete | `Remove-Item .\old -Recurse -Force` | `rmdir /S /Q old` | `rm -rf old` |

<badge color="danger">Destructive</badge> `-Recurse`, `/S`, and `-rf` remove contents. Do not copy a destructive command blindly. First run `Get-Location` and `Get-ChildItem` and confirm the exact target. Avoid wildcards in deletion until you have previewed matches.

## Find files
```powershell
Get-ChildItem -Path . -Filter 'README.md' -Recurse
Get-ChildItem -Path . -Filter '*.py' -File -Recurse
Get-ChildItem -Path . -Include *.js,*.ts -File -Recurse
```
CMD: `dir /S /B *.py`  
Git Bash: `find . -type f -name '*.py'`

## Wildcards
- `*` matches zero or more characters: `Get-ChildItem *.txt`.
- `?` matches one character: `Get-ChildItem file?.txt`.
- PowerShell `-Filter` is often faster for simple filename matching.

## Verify changes
```powershell
Get-ChildItem -Force
tree /F
Test-Path .\README.md
```
`Test-Path` returns `True` or `False` and is useful before scripts perform file operations.
