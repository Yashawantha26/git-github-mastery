# Configure Git Username and Email
Git records an author name and email in commits. Configure them:
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```
`--global` applies to your user account. Omit it inside a repository to set repository-local values. Local settings override global settings. Use an email address you intend to associate with commits; GitHub also provides privacy options and a no-reply address. These settings are not authentication credentials.
