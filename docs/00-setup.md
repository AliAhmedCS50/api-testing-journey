# Lesson 0 — Setup

Install these once. Tick each when done.

- [ ] **Postman** desktop app — https://www.postman.com/downloads/ (create a free account and sign in; needed later for the AI/MCP connector)
- [ ] **Git** — https://git-scm.com/download/win (defaults are fine)
- [ ] **Node.js LTS** — https://nodejs.org (needed for Newman in Lesson 4)
- [ ] **Java JDK 17 or 21** — https://adoptium.net (Temurin; tick "Set JAVA_HOME" during install)
- [ ] **IntelliJ IDEA Community** — https://www.jetbrains.com/idea/download/ (Maven is built in)
- [ ] **VS Code** (optional, for editing Markdown/JSON)

## Check the installs
Open a **new** PowerShell window:
```powershell
git --version
node --version
java -version
```
Each should print a version number.

## Create the repo
1. On GitHub: **New repository** → name `api-testing-journey` → Public → no README (we already have one) → Create.
2. Unzip the starter files to `C:\Users\<you>\api-testing-journey`, then:
```powershell
cd ~\api-testing-journey
git init
git add .
git commit -m "Lesson 0: project setup"
git branch -M main
git remote add origin https://github.com/<your-username>/api-testing-journey.git
git push -u origin main
```
