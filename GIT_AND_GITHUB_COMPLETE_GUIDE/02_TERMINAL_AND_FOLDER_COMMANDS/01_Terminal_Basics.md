# Terminal Basics
A terminal accepts text commands for navigating folders and running programs. A **shell** (such as PowerShell, Bash or Zsh) interprets those commands. Commands and options can differ between shells.

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Print current directory (Bash/Git Bash) | `pwd` |
| `ls` | List files (Bash/Git Bash) | `ls -la` |
| `cd` | Change directory | `cd projects` |
| `cd ..` | Move to parent directory | `cd ..` |
| `cd ~` | Go to home directory in Bash-like shells | `cd ~` |
| `mkdir` | Create directory | `mkdir demo` |
| `touch` | Create empty file/update timestamp in Unix-like shells | `touch README.md` |
| `cat` | Display or concatenate file content | `cat README.md` |
| `echo` | Print text; can redirect to a file | `echo "Hello" > hello.txt` |
| `cp` | Copy files | `cp a.txt backup.txt` |
| `mv` | Move or rename | `mv old.txt new.txt` |
| `rm` | Remove a file | `rm old.txt` |
| `rm -r` | Remove directory tree | `rm -r old-folder` |
| `clear` | Clear terminal display | `clear` |
| `code .` | Open current folder in VS Code, if command installed | `code .` |

**Caution:** `rm -r` deletes recursively. Check the path before running it. Shell aliases and command behavior can vary.
