# Terminal Commands Cheat Sheet
| Task | Bash/Git Bash | PowerShell |
|---|---|---|
| Current folder | `pwd` | `Get-Location` |
| List files | `ls -la` | `Get-ChildItem -Force` |
| Enter folder | `cd name` | `Set-Location name` |
| Parent folder | `cd ..` | `cd ..` |
| Home folder | `cd ~` | `cd ~` |
| Create folder | `mkdir name` | `New-Item -ItemType Directory name` |
| Create file | `touch file` | `New-Item -ItemType File file` |
| Read file | `cat file` | `Get-Content file` |
| Write file | `echo text > file` | `Set-Content file text` |
| Append | `echo text >> file` | `Add-Content file text` |
| Copy | `cp a b` | `Copy-Item a b` |
| Move/rename | `mv a b` | `Move-Item a b` |
| Delete file | `rm file` | `Remove-Item file` |
| Clear screen | `clear` | `Clear-Host` |
| Open VS Code | `code .` | `code .` |

Check the shell before copying commands. `rm -r` and `Remove-Item -Recurse` can delete entire directory trees.
