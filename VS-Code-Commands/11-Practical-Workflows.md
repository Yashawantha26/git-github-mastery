# 11 — Practical Real-World Workflows

All examples assume Windows PowerShell and installed tools. Replace sample names and paths.

## 1. Create a static HTML website
```powershell
Set-Location ([Environment]::GetFolderPath('Desktop'))
mkdir MyWebsite
cd MyWebsite
New-Item index.html,style.css,script.js
Set-Content index.html '<!doctype html><html><head><meta charset="utf-8"><title>My Website</title><link rel="stylesheet" href="style.css"></head><body><h1>Hello, web!</h1><button id="hello">Click</button><script src="script.js"></script></body></html>'
Set-Content style.css 'body { font-family: Arial; margin: 2rem; }'
Set-Content script.js "document.querySelector('#hello').addEventListener('click', () => alert('Hello!'));"
code .
```
Install/enable Live Server, right-click `index.html` → **Open with Live Server**. Verify the page opens in a browser and the button works.

## 2. Create a Python project
```powershell
mkdir PythonStarter
cd PythonStarter
py -m venv .venv
.\.venv\Scripts\Activate.ps1
New-Item main.py,requirements.txt,.gitignore
Set-Content main.py "print('Python project is running')"
Set-Content requirements.txt ''
Set-Content .gitignore ".venv/`n__pycache__/`n.env"
python main.py
python -m pip freeze > requirements.txt
```
Expected: `Python project is running`. If activation is blocked, invoke `\.venv\Scripts\python.exe main.py` directly. Verify with `python --version` and `Get-ChildItem`.

## 3. Create a React project with Vite
```powershell
node --version
npm --version
npm create vite@latest campus-ui -- --template react
cd campus-ui
npm install
npm run dev
```
Open the local URL printed by Vite (often `http://localhost:5173`). Verify the starter page loads. Stop the server with `Ctrl + C`.

## 4. Create a Node.js project
```powershell
mkdir node-api-demo
cd node-api-demo
npm init -y
New-Item server.js
Set-Content server.js "console.log('Node app started');"
node server.js
```
Expected: `Node app started`. To define an npm script, edit `package.json` and add `"start": "node server.js"` under `scripts`, then run `npm start`.

## 5. Create and run a Java project
```powershell
mkdir JavaStarter
cd JavaStarter
New-Item Main.java
Set-Content Main.java 'public class Main { public static void main(String[] args) { System.out.println("Hello Java"); } }'
javac Main.java
java Main
```
Expected: `Hello Java`. Verify `javac -version` and `java -version`. If the compiler is missing, install a JDK and configure PATH.

## 6. Upload a project to GitHub
Create an empty GitHub repository first, then:
```powershell
cd C:\path\to\MyProject
git init
git branch -M main
git add .
git status
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```
Verify on GitHub that expected files appear. If a remote already exists, inspect `git remote -v` rather than adding a second `origin`.

## 7. Clone an existing project
```powershell
cd C:\Projects
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
git status
```
Then install project dependencies according to its README (for example `npm install` or `python -m pip install -r requirements.txt`). Verify the correct branch and project root.

## 8. Update an existing GitHub project
```powershell
git status
git pull --ff-only
# edit files and run tests
git diff
git add .
git diff --staged
git commit -m "Update project documentation"
git push
```
Do not stage `.env`, credentials or generated dependencies. Verify the pushed commit on GitHub.

## 9. Create and merge a feature branch
```powershell
git switch main
git pull --ff-only
git switch -c feature/contact-page
# make changes and test
git add .
git commit -m "feat: add contact page"
git push -u origin feature/contact-page
```
Open a pull request on GitHub, request review, address feedback, then merge using the team's chosen strategy. After merge:
```powershell
git switch main
git pull --ff-only
git branch -d feature/contact-page
```
Delete remote branch in GitHub or with `git push origin --delete feature/contact-page` after confirming merge.

## 10. Collaborate with team members
1. Agree on branch naming, commit style, review rules and protected branches.
2. Each member clones the same repository and creates a separate feature branch.
3. Before work, fetch/pull the latest base branch.
4. Commit small, tested changes and push feature branches.
5. Open PRs; reviewers check code, tests and security.
6. Resolve conflicts with the team; do not overwrite another person's work.
7. Merge via PR, then update local `main`.

Useful commands:
```powershell
git fetch origin
git branch -a
git switch -c feature/my-task origin/main
git status
git log --oneline --graph --all
```

## Completion checklist
- [ ] Project opens from its root folder in VS Code.
- [ ] Required runtime/compiler version is installed.
- [ ] App runs and has been tested.
- [ ] Git status is understood; no unintended files are staged.
- [ ] Secrets and local dependencies are ignored.
- [ ] Changes are committed and pushed to the correct branch.
