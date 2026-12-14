# Nuxt automatic dependency installation issue on Windows  
  
This repository documents an issue encountered when creating a new Nuxt project on Windows.  
  
## Steps to reproduce  
  
1. Run `npm create nuxt@latest my-project`.  
2. Select the minimal template.  
3. Select npm as the package manager.  
4. Choose to initialize Git.  
5. Wait for automatic dependency installation.  
  
## Observed behaviour  
  
The installer displays:  
  
`npm i has produced no output for 30s and may be stuck`  
  
The scaffolding process does not complete normally.  
  
## Workaround  
  
Terminate the scaffolding process, enter the generated project directory, and run:  
  
`npm install`  
  
Dependencies install successfully, and `npm run dev` starts the application.  
  
## Environment  
  
- Windows 10 (build 22000)  
- Node.js v24.18.0  
- npm 11.16.0  
