# 04 — Terminal and System Commands

## System information
| Command | Purpose | Example | Shell |
|---|---|---|---|
| `whoami` | Current account identity | `whoami` | PowerShell, CMD, Git Bash |
| `hostname` | Computer name | `hostname` | PowerShell, CMD, Git Bash |
| `systeminfo` | Windows OS and hardware summary | `systeminfo` | Windows CMD / PowerShell |
| `ipconfig` | IP configuration | `ipconfig /all` | Windows CMD / PowerShell |
| `ping` | Test reachability/latency | `ping example.com` | All; network policy may block ICMP |
| `tracert` | Trace network route | `tracert example.com` | Windows; Bash commonly `traceroute` |
| `nslookup` | Query DNS | `nslookup example.com` | All |
| `curl` | Make HTTP requests / transfer data | `curl -I https://example.com` | Modern Windows, Bash; PowerShell 5.1 may alias curl to Invoke-WebRequest—use `curl.exe` there |
| `tasklist` | List Windows processes | `tasklist` | CMD / PowerShell |
| `taskkill` | End a process | `taskkill /PID 1234 /T` | CMD / PowerShell; careful |
| `Get-Process` | List processes | `Get-Process` | PowerShell |
| `Stop-Process` | Stop a process | `Stop-Process -Id 1234` | PowerShell; careful |
| `where` | Locate executable on PATH | `where.exe python` | Windows; use `where` explicitly in PowerShell to avoid alias ambiguity |
| `Get-Command` | Resolve command implementation | `Get-Command python` | PowerShell |
| `help` | Help system | `Get-Help Get-ChildItem -Examples` | PowerShell; CMD `help` |
| `history` | Bash history display | `history` | Git Bash |
| `Get-History` | Current PowerShell session history | `Get-History` | PowerShell |

## Common command examples
```powershell
whoami
hostname
systeminfo | Select-String 'OS Name','OS Version'
ipconfig /all
ping -n 4 example.com
tracert example.com
nslookup example.com
curl.exe -I https://example.com
tasklist | Select-String 'Code'
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Command git
Get-History
```

**Command:** `Get-Process | Sort-Object CPU -Descending | Select-Object -First 10`  
**Purpose:** Shows the ten processes with the highest reported CPU-time value.  
**Shell:** PowerShell.  
**Syntax:** `Get-Process | Sort-Object <property> -Descending | Select-Object -First <count>`  
**Example:** above.  
**Explanation:** The pipeline passes process objects between cmdlets; it does not merely pass formatted text.  
**Expected output:** A table of process names, IDs and CPU values.  
**When to use:** Identifying processes consuming resources.  
**Important note:** CPU time is cumulative process time, not an instantaneous percentage.

## Pipes and redirection
- Pipe `|` sends output to another command.
- `>` writes output to a file and replaces it; `>>` appends.
- `2>` redirects errors; `*>` redirects all PowerShell streams.
- CMD and Bash support `|`, `>`, `>>`, `2>` with shell-specific details.

```powershell
Get-ChildItem | Sort-Object Name | Out-File listing.txt
Get-ChildItem > listing.txt
'new line' >> listing.txt
Get-ChildItem missing 2> errors.txt
```

## Environment variables and PATH
```powershell
$env:USERNAME                 # read variable
$env:PATH                     # show PATH
$env:MY_APP = 'development'   # current PowerShell process only
[Environment]::GetEnvironmentVariable('Path','User')
```
CMD: `echo %PATH%`, `set MY_APP=development` (current CMD process).  
Git Bash: `echo "$PATH"`, `export MY_APP=development` (current shell).  
For persistent changes, use Windows **System Properties → Environment Variables** or an installer. Avoid replacing PATH wholesale; append entries carefully.

## Command chaining and exit codes
- PowerShell: `;` runs the next statement regardless of prior success. `&&` and `||` are available in PowerShell 7+; Windows PowerShell 5.1 does not support them as pipeline chain operators.
- CMD: `command1 && command2` runs second on success; `command1 || command2` runs second on failure.
- Bash: same common `&&` and `||` behaviour.
- PowerShell native process exit code: `$LASTEXITCODE`. CMD/Bash: `%ERRORLEVEL%` / `$?` (Bash status).

```powershell
python --version
$LASTEXITCODE
```

## Search text
```powershell
Get-ChildItem -Recurse -File | Select-String -Pattern 'TODO'
Select-String -Path .\*.py -Pattern 'def main'
```
CMD: `findstr /S /N /I "TODO" *.py`  
Git Bash: `grep -Rni "TODO" .`

## Process management safety
Before stopping a process, identify it with `Get-Process` or `tasklist`. Prefer stopping a process by a known PID or exact process name. Avoid broad force-kill commands; they may close unsaved work.
