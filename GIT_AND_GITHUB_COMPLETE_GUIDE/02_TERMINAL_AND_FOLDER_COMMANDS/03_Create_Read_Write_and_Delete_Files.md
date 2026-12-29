# Create, Read, Write and Delete Files
**Bash/Git Bash:**
```bash
touch notes.md
echo "# Notes" > notes.md
echo "More notes" >> notes.md
cat notes.md
cp notes.md notes-copy.md
mv notes-copy.md archive.md
rm archive.md
```
`>` replaces file content; `>>` appends. `rm` deletes a file.

**PowerShell:**
```powershell
New-Item -ItemType File -Path notes.md
Set-Content -Path notes.md -Value "# Notes"
Add-Content -Path notes.md -Value "More notes"
Get-Content notes.md
Copy-Item notes.md notes-copy.md
Move-Item notes-copy.md archive.md
Remove-Item archive.md
```
PowerShell supports `New-Item` instead of relying on Unix `touch`. Confirm the path before deleting.
