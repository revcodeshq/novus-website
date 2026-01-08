---
description: Deploy static site to GitHub Pages
---

# Deploy to GitHub Pages

Follow these steps to host your website for free on GitHub.

## 1. Initialize Git (Local)
If you haven't already:
```bash
git init
git add .
git commit -m "Initial commit"
```

## 2. Create GitHub Repository
1. Go to [github.com/new](https://github.com/new).
2. Name your repository (e.g., `novus-website`).
3. Make it **Public**.
4. Click **Create repository**.

## 3. Push Code
Copy the commands shown on GitHub under "…or push an existing repository from the command line" and run them in your terminal. They will look like this:

```bash
git remote add origin https://github.com/revcodeshq/novus-website.git
git branch -M main
git push -u origin main
```

## 4. Enable GitHub Pages
1. Go to your repository **Settings** tab.
2. Click **Pages** in the left sidebar.
3. Under **Build and deployment** > **Branch**, select `main` and `/ (root)`.
4. Click **Save**.

## 5. View Site
Wait about 1-2 minutes. Your live URL will appear at the top of the Pages settings (usually `https://revcodeshq.github.io/novus-website/`).
