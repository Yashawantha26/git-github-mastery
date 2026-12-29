# Linux and macOS Terminal Commands
Common Bash/Zsh commands include `pwd`, `ls -la`, `cd`, `mkdir -p`, `touch`, `cat`, `echo`, `cp`, `mv`, `rm`, `clear` and `code .`. Example:
```bash
mkdir -p web-demo/{src,docs}
touch web-demo/README.md
cd web-demo
pwd
find . -maxdepth 2 -type f
```
Brace expansion is supported by common Bash/Zsh shells but is not universal. macOS uses BSD variants of some utilities, while Linux often uses GNU variants; advanced flags can differ.
