# Install Git on Linux and macOS
Use your distribution's trusted package manager and official documentation.

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install git
```
**Fedora:**
```bash
sudo dnf install git
```
**macOS:** install Apple's Command Line Tools with `xcode-select --install`, or install Git using a trusted package manager such as Homebrew (`brew install git`) if Homebrew is already set up.

Verify:
```bash
git --version
```
Package names and versions can vary by operating-system release. Prefer the official Git installation page: https://git-scm.com/downloads.
