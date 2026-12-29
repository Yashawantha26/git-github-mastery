# 05 — Programming Commands

Install each language runtime/compiler separately. Check the official installer documentation for current supported versions.

## HTML, CSS and JavaScript
HTML and CSS are browser assets; they do not require a compiler for a basic static page. JavaScript runs in a browser or Node.js.

```powershell
mkdir WebDemo
cd WebDemo
New-Item index.html,style.css,script.js
code .
```
Add a stylesheet and script reference to `index.html`, then use VS Code's Live Server extension: right-click `index.html` → **Open with Live Server**. The extension serves files locally and refreshes the browser; it is not a production hosting service.

Run JavaScript with Node:
```powershell
node --version
node .\script.js
```
Debug: open the JS file, set a breakpoint by clicking the gutter, press F5, select a Node.js debug configuration if prompted. Browser JavaScript can be debugged in the browser's developer tools or VS Code with a configured browser debugger.

## Python
```powershell
py --version                 # Windows Python launcher, if installed
python --version
New-Item main.py
py .\main.py
py -m pip install requests
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install requests
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
deactivate
```
If PowerShell blocks activation, use the non-activation route `\.venv\Scripts\python.exe -m pip install ...` or review the official execution-policy guidance; do not weaken machine-wide policy casually. CMD activation: `.venv\Scripts\activate.bat`. Git Bash activation: `source .venv/Scripts/activate`. `deactivate` exits an activated environment.

**Command:** `py -m venv .venv`  
**Purpose:** Creates an isolated Python environment.  
**Shell:** PowerShell / CMD / Git Bash on Windows with Python launcher.  
**Syntax:** `py -m venv <directory>`  
**Example:** `py -m venv .venv`  
**Explanation:** Runs Python's `venv` module and places environment files in `.venv`.  
**Expected output:** Often no text; `.venv` directory is created.  
**When to use:** Keep project dependencies separate from global Python packages.  
**Important note:** Add `.venv/` to `.gitignore`; do not commit the environment directory.

## Java
Install a JDK (not just a JRE) to compile source.
```powershell
java -version
javac -version
New-Item Hello.java
javac Hello.java
java Hello
```
`javac` compiles `Hello.java` to bytecode (typically `Hello.class`). `java Hello` launches the class by name, without `.class`. The class name and filename must match for a public class. For package-based projects, compile/run with the correct source root or use a build tool such as Maven/Gradle.

## Node.js and npm
```powershell
node --version
npm --version
mkdir node-demo
cd node-demo
npm init -y
npm install express
npm install --save-dev nodemon
npm uninstall express
npm update
npm run
```
- `npm init -y`: creates a default `package.json`.
- `npm install package`: installs a dependency and records it.
- `npm install`: installs dependencies declared in `package.json` / lockfile.
- `npm uninstall package`: removes a dependency.
- `npm update`: updates dependencies within allowed version ranges; review changes and test.
- `npm run`: lists scripts.
- `npm start` and `npm run dev`: run scripts only if `start` / `dev` are defined in `package.json`.

Example `package.json` scripts:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  }
}
```

## React project
For a new React app, use a maintained starter such as Vite:
```powershell
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```
Choose the framework/template appropriate to the project; follow its generated instructions. Keep `package-lock.json` in source control and normally do not commit `node_modules`.

## PHP
```powershell
php --version
php .\hello.php
php -S localhost:8000 -t public
```
The built-in PHP server is for local development/testing, not a hardened production server. Ensure the `public` directory exists and contains the entry page.

## C and C++
A compiler is required. On Windows, install MSYS2/MinGW-w64, Visual Studio Build Tools, or another supported toolchain and ensure its compiler is on PATH.
```powershell
gcc --version
g++ --version
gcc main.c -o main.exe
.\main.exe
g++ main.cpp -o main.exe
.\main.exe
```
With MSVC, use the Developer Command Prompt and `cl /EHsc main.cpp`. Compiler commands and executable suffixes differ by toolchain. Do not assume `gcc` is included with VS Code.

## Verify tool availability
```powershell
Get-Command python,py,node,npm,java,javac,php,gcc,g++ -ErrorAction SilentlyContinue
```
No result for a tool usually means it is not installed or is not on PATH.
