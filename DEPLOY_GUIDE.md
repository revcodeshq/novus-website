# Deployment Notes

## Git Setup
```bash
git init
git add .
git commit -m "Init"
```

## GitHub Repo
1. Create new public repo: `novus-website`
2. Run standard push commands:

## 3. Push Code
Copy the commands shown on GitHub under "…or push an existing repository from the command line" and run them in your terminal. They will look like this:

```bash
git remote add origin https://github.com/revcodeshq/novus-website.git
git branch -M main
git push -u origin main
```

## GitHub Pages Settings
1. Repo Settings -> Pages
2. Source: `Deploy from a branch`
3. Branch: `main` / `root`
4. Save

## Live URL
`https://revcodeshq.github.io/novus-website/`
