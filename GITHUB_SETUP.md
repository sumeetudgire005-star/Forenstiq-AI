# 🚀 GitHub Setup Guide - Chakravyuh 2.0 Forensic Dashboard

## ✅ What's Already Done

Your project is **Git-initialized** with:
- ✅ Initial commit created
- ✅ `.gitignore` configured
- ✅ `README.md` with full documentation
- ✅ `LICENSE` (MIT)
- ✅ All source files tracked

**Current Status:**
```
Commit: e3421fd - Initial commit: Chakravyuh 2.0 Forensic Dashboard v1.0
Branch: master
Files: 6 (index.html, styles.css, app.js, README.md, LICENSE, .gitignore)
```

---

## 🔗 STEP 1: Create GitHub Repository

### Option A: Using GitHub CLI (Recommended - 30 seconds)

```bash
# 1. Install GitHub CLI (one-time)
# Windows: winget install --id GitHub.cli
# Mac: brew install gh
# Linux: sudo apt install gh

# 2. Login to GitHub
gh auth login
# Follow browser prompts to authorize

# 3. Create repo and push (from your project folder)
gh repo create chakravyuh-forensic-frontend --public --push

# DONE! Your code is now on GitHub 🎉
```

### Option B: Manual Setup (No CLI)

```bash
# 1. Go to github.com → Click "+" → "New repository"
# 2. Name: chakravyuh-forensic-frontend
# 3. Description: AI Forensic Evidence Verification Engine
# 4. Public (for hackathon judges)
# 5. Click "Create repository"

# 6. Back in terminal, link your local repo:
git remote add origin https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
git branch -M main
git push -u origin main

# DONE! 🎉
```

---

## 📋 STEP 2: Verify GitHub Setup

After pushing, verify everything is correct:

```bash
# Check remote is linked
git remote -v
# Should show:
# origin  https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git (fetch)
# origin  https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git (push)

# Check branch
git branch -a
# Should show:
# * main
#   remotes/origin/main

# View your repo
# https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend
```

---

## 🌐 STEP 3: Enable GitHub Pages (Live Demo)

This makes your dashboard **live on the internet** for judges!

### Automatic (Recommended)

```bash
# 1. Go to your GitHub repo
# 2. Settings → Pages
# 3. Source: Deploy from a branch
# 4. Branch: main / (root)
# 5. Click Save

# Your live URL:
# https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend
```

### Manual via GitHub CLI

```bash
gh repo edit --enable-pages --pages-branch main --pages-path /
```

**Test your live demo:**
- Wait 1-2 minutes for deployment
- Visit: `https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend`
- You should see your forensic dashboard!

---

## 👥 STEP 4: Add Team Members

### Add Collaborators

```bash
# Via GitHub Web:
# 1. Go to repo → Settings → Collaborators
# 2. Click "Add people"
# 3. Enter teammate username
# 4. Select permission: "Maintain" (can push)
# 5. Send invite

# Teammates will get email invite
# They can then clone and contribute
```

### Team Workflow

```bash
# Each team member:

# 1. Clone the repo (first time)
git clone https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
cd chakravyuh-forensic-frontend

# 2. Daily workflow
git pull origin main              # Get latest changes
# Make your changes in Kiro/VSCode
git add .
git commit -m "feat: Updated animation timing"
git push origin main              # Share with team

# 3. Create feature branches (optional)
git checkout -b feature/new-tab
# Make changes
git push origin feature/new-tab
# Create Pull Request on GitHub
```

---

## 🔐 STEP 5: Branch Protection (Optional but Recommended)

Protect `main` branch from accidental pushes:

```bash
# Via GitHub Web:
# 1. Settings → Branches
# 2. Add rule → Branch name pattern: main
# 3. Enable:
#    - Require pull request reviews before merging
#    - Require status checks to pass
# 4. Save

# Now all changes must go through Pull Requests
```

---

## 📊 STEP 6: GitHub Actions (Auto-Deploy)

Optional: Auto-deploy on every push to main

```bash
# Create .github/workflows/deploy.yml
# (Kiro can create this file)

name: Deploy to GitHub Pages
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

---

## 🎯 STEP 7: Your 30-Second Pitch to Judges

**Copy-paste this:**

> "**Chakravyuh 2.0** - AI Forensic Evidence Verification Engine
>
> **GitHub:** github.com/YOURUSERNAME/chakravyuh-forensic-frontend
> **Live Demo:** YOURUSERNAME.github.io/chakravyuh-forensic-frontend
>
> **Tech Stack:** Vanilla HTML/CSS/JS, Heroicons, Canvas heatmaps, jsPDF reports
>
> **Features:** Multi-modal deepfake detection, chain-of-custody tracking, IT Act 65B compliance, 60fps animations
>
> **Team:** 4 developers collaborating in real-time on GitHub
>
> **Status:** Production-ready, zero backend required, runs entirely in browser"

---

## 📈 Monitoring Your GitHub Repo

### Check Stats
```bash
# View commits
git log --oneline -10

# View contributors
git shortlog -sn

# View branches
git branch -a

# View file changes
git diff HEAD~1
```

### GitHub Web Dashboard
- **Insights** → See commit history, contributors, traffic
- **Actions** → View deployment status
- **Releases** → Create version releases for judges
- **Discussions** → Team communication

---

## 🚨 Common Issues & Fixes

| Issue | Solution |
|-------|----------|
| "Permission denied (publickey)" | Run `gh auth login` or add SSH key |
| "fatal: not a git repository" | Run `git init` in project folder |
| "failed to push" | Run `git pull origin main` first |
| "Pages not deploying" | Wait 2-3 minutes, check Settings → Pages |
| "Merge conflicts" | Resolve in editor, then `git add . && git commit` |

---

## 📝 Commit Message Best Practices

```bash
# Good commit messages:
git commit -m "feat: Add heatmap overlay to deepfake cards"
git commit -m "fix: Resolve drag-drop animation stutter"
git commit -m "docs: Update README with API integration guide"
git commit -m "style: Improve mobile responsiveness"
git commit -m "refactor: Simplify hash verification logic"

# Bad commit messages:
git commit -m "update"
git commit -m "fix stuff"
git commit -m "asdf"
```

---

## 🎓 Learning Resources

- [GitHub Docs](https://docs.github.com)
- [Git Cheat Sheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
- [GitHub Pages Guide](https://pages.github.com)
- [Markdown Guide](https://www.markdownguide.org)

---

## ✅ Final Checklist

- [ ] GitHub account created
- [ ] Repository created (`chakravyuh-forensic-frontend`)
- [ ] Code pushed to GitHub
- [ ] GitHub Pages enabled
- [ ] Live demo URL working
- [ ] Team members added as collaborators
- [ ] README.md visible on GitHub
- [ ] Judges can access live demo
- [ ] Commit history shows your work
- [ ] Ready for hackathon submission!

---

## 🏆 You're Ready!

Your forensic dashboard is now:
- ✅ Version controlled with Git
- ✅ Hosted on GitHub
- ✅ Live on the internet
- ✅ Shareable with judges
- ✅ Collaborative for your team

**Share these links with judges:**
- GitHub Repo: `https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend`
- Live Demo: `https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend`

**Good luck at the hackathon! 🚀**

---

*Last Updated: March 6, 2026*
