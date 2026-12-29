# Windows PowerShell Command Reference
| Task | PowerShell command | Example |
|---|---|---|
| Current directory | `Get-Location` | `Get-Location` |
| List files | `Get-ChildItem` or `dir` | `Get-ChildItem -Force` |
| Change folder | `Set-Location` / `cd` | `cd .\src` |
| Create folder | `New-Item` | `New-Item -ItemType Directory docs` |
| Create file | `New-Item` | `New-Item -ItemType File notes.md` |
| Copy | `Copy-Item` | `Copy-Item a.txt b.txt` |
| Move/rename | `Move-Item` | `Move-Item old.txt new.txt` |
| Delete | `Remove-Item` | `Remove-Item old.txt` |
| Clear screen | `Clear-Host` / `cls` | `Clear-Host` |
| Read file | `Get-Content` | `Get-Content README.md` |

PowerShell has aliases such as `ls`, `dir`, `cd`, `cp`, `mv` and `rm`, but their parameter behavior is PowerShell behavior, not necessarily the Unix program behavior. `touch` and options like `mkdir -p` are not portable PowerShell assumptions.
