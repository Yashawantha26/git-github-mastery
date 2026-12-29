# Create a Project from the VS Code Terminal
Open VS Code, choose **Terminal → New Terminal**, and check the active shell. In Bash/Git Bash:
```bash
mkdir git-practice
cd git-practice
mkdir docs src
touch README.md docs/notes.md src/app.py
code .
```
Explanation:
1. `mkdir git-practice` creates the project directory.
2. `cd git-practice` enters it.
3. `mkdir docs src` creates two subdirectories.
4. `touch ...` creates three empty files.
5. `code .` opens the current folder in VS Code (if the shell command is installed).

PowerShell equivalent:
```powershell
New-Item -ItemType Directory git-practice
Set-Location git-practice
New-Item -ItemType Directory docs,src
New-Item -ItemType File README.md,docs/notes.md,src/app.py
code .
```
Verify with `Get-ChildItem -Recurse` in PowerShell or `find . -maxdepth 3 -print` in Bash. If `code` is not recognized, open VS Code manually and use **File → Open Folder**.
