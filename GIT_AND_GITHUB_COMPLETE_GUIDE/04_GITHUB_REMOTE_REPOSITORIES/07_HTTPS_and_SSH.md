# HTTPS and SSH Authentication
**HTTPS** uses an HTTPS remote URL and typically a browser/credential-manager sign-in or a personal access token when a token is required. **SSH** uses a public/private key pair. Keep the private key private; upload only the public key to your GitHub account.

Examples:
```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```
Do not paste tokens into chat, source files, terminal screenshots or public repositories. Follow current GitHub documentation because authentication flows and recommended credential tools can change.
