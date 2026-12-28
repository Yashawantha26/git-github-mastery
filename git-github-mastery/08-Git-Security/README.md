# Module 08: Git and GitHub Security

[← Workflows](../07-Professional-Workflows/README.md) · [Home](../README.md) · [Next: Real-World Development →](../09-Real-World-Development/README.md)

## Introduction
Git remembers everything, including mistakes. One committed password can be copied within minutes.

## Learning objectives
- Protect your account and keys.
- Keep secrets out of repositories.
- Respond correctly to a leaked secret.
- Harden a repository.

## Detailed explanations

### SSH keys
The private key stays on your computer; the public key goes to GitHub. Use `ed25519`, protect it with a passphrase, use one key per device and delete keys for lost devices.

### Personal Access Tokens
Prefer fine-grained tokens with selected repositories, minimum permissions and an expiry. Revoke unused ones. Inside GitHub Actions use the automatic `GITHUB_TOKEN` where possible.

### Secret management and `.env`
```bash
# .env  (never committed)
DATABASE_PASSWORD=real-value

# .env.example  (committed, no real values)
DATABASE_PASSWORD=
```
```gitignore
.env
.env.*
!.env.example
```
For automation, store values in **Settings → Secrets and variables → Actions** and read them as `${{ secrets.NAME }}`. Anything bundled into browser code is public: in React or Next.js, variables prefixed `VITE_`, `REACT_APP_` or `NEXT_PUBLIC_` are **not** secret.

### Secret scanning and push protection
GitHub **secret scanning** looks for known token formats. **Push protection** blocks many of them before they are pushed. It is available free for public repositories; private repositories may need a paid security product. It cannot recognise every secret.

### Accidentally committed a secret?
1. **Revoke or rotate it first.** Assume it is compromised.
2. Check the provider's logs for misuse.
3. Remove it from the current code.
4. If needed, purge history.
5. Tell your team.

Not yet pushed, latest commit:
```bash
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit --amend --no-edit
```

### Removing sensitive data from history
Install `git-filter-repo` (a separate tool), work on a fresh clone, then:
```bash
git clone https://github.com/USER/REPO.git cleanup && cd cleanup
git filter-repo --sensitive-data-removal --invert-paths --path .env
git remote -v   # filter-repo removes origin by default; add it back if missing
git push --force --mirror origin
```
`--sensitive-data-removal` needs a recent filter-repo (2.47+). A mirror push overwrites all branches and tags, so coordinate first. Collaborators must re-clone. Forks, caches and PR references may still hold the data: contact GitHub Support and see [GitHub's guide](https://docs.github.com/).

### Two-factor authentication (2FA)
Use an authenticator app, passkey or security key, and store recovery codes offline.

### Secure repository practices
- Protect `main`; require reviews and status checks.
- Enable Dependabot alerts and updates.
- Review collaborators regularly.
- Add `SECURITY.md` explaining how to report vulnerabilities.
- Pin third-party Actions to a full commit SHA.
- Do not run untrusted PR code with secrets (be careful with `pull_request_target`).
- Optionally sign commits:
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```
Also add the key to GitHub as a **signing** key.

## Important terminology

| Term | Meaning |
|---|---|
| Rotate | Replace a secret with a new one |
| Least privilege | Only the access needed |
| 2FA | A second proof of identity |
| Signed commit | Cryptographically verifiable author |

## Commands and syntax

| Task | Syntax |
|---|---|
| Is a file ignored? | `git check-ignore -v <file>` |
| Is it tracked? | `git ls-files <file>` |
| Search history | `git log -S "<text>" --all --oneline` |
| Who added a file? | `git log --all --oneline -- <file>` |
| Verify signatures | `git log --show-signature` |

## Examples
```bash
git log --all --oneline -- .env
git grep -niE "password|secret|api[_-]?key"
```

## Practical demonstration
In a throwaway repository, commit a **fake** password, find it with `git log -S`, then remove it with the amend steps above. Never practise with real credentials.

## Common errors

| Mistake | Why it fails |
|---|---|
| Deleting the file in a new commit | Old commits still contain it |
| Adding to `.gitignore` afterwards | Tracked files stay tracked |
| Rewriting history without rotating | Copies already exist |
| Token in a remote URL | Saved in plain text in `.git/config` |

## Best practices
- Add `.gitignore` before the first `git add .`.
- Review staged changes.
- Keep secrets in a secret manager.

## Interview questions
1. **First step after leaking a key?** Revoke or rotate it.
2. **Is a private repository safe for secrets?** No; many people and tools may have access.
3. **Public vs private SSH key?** Share the public, guard the private.
4. **What is push protection?** Blocking a push that contains a recognised secret.

## Module summary
Prevent leaks, limit access, and when something leaks, rotate first and clean second.

## Practice exercises
1. Enable 2FA and review your account's keys and tokens.
2. Create `.env.example` for a project.
3. Practise history cleanup with a fake secret on a disposable clone.
4. Write a `SECURITY.md`.

---
[← Workflows](../07-Professional-Workflows/README.md) · [Home](../README.md) · [Next: Real-World Development →](../09-Real-World-Development/README.md)
