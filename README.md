# 🚀 GitHub Pages Deployment (CI/CD Project)

## 📌 Project Question
This project is from [roadmap.sh](https://roadmap.sh/projects/github-actions-deployment-workflow).

> Write a simple GitHub Actions workflow to deploy a static website to GitHub Pages.  
The workflow should:
- Deploy only when `index.html` is changed.
- Make the website live on GitHub Pages.

---

## 🔗 Project Links
- **GitHub Repository:** [gh-deployment-workflow](https://github.com/bhavyareddyk1999-blip/gh-deployment-workflow)  
- **Live Website:** [https://bhavyareddyk1999-blip.github.io/gh-deployment-workflow/](https://bhavyareddyk1999-blip.github.io/gh-deployment-workflow/)

---

## 🛠 Steps I Did
1. Created a GitHub repository called `gh-deployment-workflow`.  
2. Added a simple `index.html` file with the message **"Hello, GitHub Actions!"**.  
3. Added a `README.md` to document the project.  
4. Wrote a GitHub Actions workflow (`deploy.yml`) inside `.github/workflows/`.  
5. Committed and pushed changes to the `main` branch.  
6. GitHub Actions automatically deployed the page to **GitHub Pages**.  

---

## ⚡ Solution (Workflow File)

`.github/workflows/deploy.yml`
```yaml
name: Deploy Website

on:
  push:
    branches:
      - main
    paths:
      - "index.html"

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./


💡 How It Works:

Whenever a change is made to index.html and pushed to main, GitHub Actions runs the workflow.

The workflow builds and deploys the updated index.html file to GitHub Pages.

The live website automatically reflects the latest version.

