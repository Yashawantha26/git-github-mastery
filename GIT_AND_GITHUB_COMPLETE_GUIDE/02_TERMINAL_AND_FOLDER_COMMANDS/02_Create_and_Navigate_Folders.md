# Create and Navigate Folders
In Bash/Git Bash:
```bash
mkdir git-practice
cd git-practice
mkdir docs src
pwd
ls -la
```
`mkdir` creates folders; `cd` enters one; `pwd` prints the current location; `ls -la` lists visible and hidden entries. `mkdir -p parent/child` creates missing parent folders as needed.

Windows PowerShell:
```powershell
New-Item -ItemType Directory -Path git-practice
Set-Location git-practice
New-Item -ItemType Directory -Name docs,src
Get-Location
Get-ChildItem -Force
```
PowerShell's `cd` is an alias for `Set-Location`.
