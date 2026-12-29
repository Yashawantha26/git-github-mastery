# 12 — Complete Command Cheat Sheet

## Navigation
| PowerShell | Meaning |
|---|---|
| `Get-Location` / `pwd` | Current directory |
| `Set-Location path` / `cd path` | Change directory |
| `cd ..` | Parent directory |
| `Get-ChildItem -Force` / `ls -Force` | List including hidden items |
| `tree /F` | Directory tree including files |
| `Clear-Host` / `cls` | Clear screen |

## Files and folders
| PowerShell | Meaning |
|---|---|
| `New-Item -ItemType Directory Demo` | Create folder |
| `New-Item -ItemType File a.txt` | Create file |
| `Get-Content a.txt` | Read file |
| `Set-Content a.txt 'text'` | Replace content |
| `Add-Content a.txt 'text'` | Append content |
| `Copy-Item a.txt b.txt` | Copy file |
| `Copy-Item src backup -Recurse` | Copy folder recursively |
| `Move-Item a.txt docs\` | Move item |
| `Rename-Item a.txt b.txt` | Rename item |
| `Remove-Item a.txt` | Delete file |
| `Remove-Item folder -Recurse` | Delete folder and contents — dangerous |
| `Get-ChildItem -Recurse -Filter '*.py'` | Find Python files |
| `Test-Path path` | Check path existence |

## System and network
`whoami` · `hostname` · `systeminfo` · `ipconfig /all` · `ping example.com` · `tracert example.com` · `nslookup example.com` · `curl.exe -I https://example.com` · `tasklist` · `Get-Process` · `Get-Command git` · `Get-History`

## Programming
| Tool | Commands |
|---|---|
| Python | `py --version`, `py main.py`, `py -m venv .venv`, `python -m pip install -r requirements.txt` |
| Node | `node -v`, `npm -v`, `npm init -y`, `npm install`, `npm run`, `npm start`, `npm run dev` |
| Java | `javac -version`, `javac Main.java`, `java Main` |
| PHP | `php -v`, `php file.php`, `php -S localhost:8000 -t public` |
| C | `gcc main.c -o main.exe`, `./main.exe` (PowerShell: ` .\main.exe`) |
| C++ | `g++ main.cpp -o main.exe`, ` .\main.exe` |

## Git
```text
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init
git status
git add .
git diff
git diff --staged
git commit -m "message"
git log --oneline --graph --all
git branch
git switch -c feature/name
git merge feature/name
git fetch origin
git pull --ff-only
git push -u origin main
git clone URL
git stash push -m "WIP"
git reflog
git revert HASH
```

## Shell equivalents
| Action | PowerShell | CMD | Git Bash |
|---|---|---|---|
| List | `Get-ChildItem` | `dir` | `ls -la` |
| Create file | `New-Item -ItemType File a.txt` | `type nul > a.txt` | `touch a.txt` |
| Read file | `Get-Content a.txt` | `type a.txt` | `cat a.txt` |
| Copy | `Copy-Item a b` | `copy a b` | `cp a b` |
| Move/rename | `Move-Item a b` | `move a b` | `mv a b` |
| Delete | `Remove-Item a` | `del a` | `rm a` |
| Clear | `Clear-Host` | `cls` | `clear` |
| Variable | `$env:NAME='x'` | `set NAME=x` | `export NAME=x` |

## Remember
- Inspect before deleting.
- Review `git diff --staged` before committing.
- `npm start` only works if a `start` script exists.
- `code .` opens the current directory, not a new project scaffold.
- `git fetch` downloads remote information; it does not merge it into your branch.
