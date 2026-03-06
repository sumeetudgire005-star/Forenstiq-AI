# ⚡ Quick Start - 5 Minutes to Live Demo

## 🎯 Your Goal
Get your forensic dashboard live on GitHub Pages in 5 minutes

---

## ✅ Step 1: Create GitHub Repo (2 min)

### Using GitHub CLI (Easiest)
```bash
# Install (one-time)
winget install --id GitHub.cli

# Login
gh auth login

# Create & push (from your project folder)
gh repo create chakravyuh-forensic-frontend --public --push
```

### OR Manual (No CLI)
```bash
# 1. Go to github.com → New Repo
# 2. Name: chakravyuh-forensic-frontend
# 3. Public → Create

# 4. In terminal:
git remote add origin https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
git branch -M main
git push -u origin main
```

---

## 🌐 Step 2: Enable GitHub Pages (1 min)

```bash
# 1. Go to your GitHub repo
# 2. Settings → Pages
# 3. Source: main / (root)
# 4. Save

# Wait 1-2 minutes...
# Your live URL: https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend
```

---

## 🧪 Step 3: Test Your Live Demo (1 min)

```bash
# Visit your live URL:
https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend

# You should see:
# ✅ Navbar with tabs
# ✅ Upload zone
# ✅ Drag-drop functionality
# ✅ All animations working
```

---

## 👥 Step 4: Add Team Members (1 min)

```bash
# GitHub Repo → Settings → Collaborators
# Click "Add people"
# Enter teammate usernames
# Send invites
```

---

## 📋 Step 5: Share with Judges (0 min)

**Copy-paste these links:**

```
GitHub: https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend
Live Demo: https://YOURUSERNAME.github.io/chakravyuh-forensic-frontend
```

---

## 🚀 Daily Workflow (For Your Team)

```bash
# Morning: Get latest changes
git pull origin main

# Work: Make changes in Kiro/VSCode

# Evening: Push your work
git add .
git commit -m "feat: Your feature description"
git push origin main

# Your changes are LIVE in 1-2 minutes! 🎉
```

---

## 🎓 Common Commands

```bash
# Check status
git status

# View commits
git log --oneline

# View remote
git remote -v

# Create feature branch
git checkout -b feature/your-feature

# Switch branch
git checkout main

# Merge branch
git merge feature/your-feature

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1
```

---

## ✨ Pro Tips

1. **Commit often** - Small, focused commits are better
2. **Descriptive messages** - "feat: Add heatmap" not "update"
3. **Pull before push** - Always `git pull` before `git push`
4. **Use branches** - Create feature branches for big changes
5. **Check live demo** - Your changes go live automatically!

---

## 🆘 Troubleshooting

| Problem | Fix |
|---------|-----|
| "fatal: not a git repository" | You're in wrong folder. `cd` to project folder |
| "Permission denied" | Run `gh auth login` |
| "failed to push" | Run `git pull origin main` first |
| "Pages not live" | Wait 2-3 minutes, refresh browser |
| "Can't see my changes" | Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac) |

---

## 📞 Need Help?

- **Git Issues**: `git status` shows what's wrong
- **GitHub Issues**: Check repo → Issues tab
- **Live Demo Issues**: Check browser console (F12)
- **Deployment Issues**: Check repo → Actions tab

---

## 🏆 You're Done!

Your forensic dashboard is now:
- ✅ On GitHub
- ✅ Live on the internet
- ✅ Shareable with judges
- ✅ Collaborative for your team

**Next:** Make changes, push to GitHub, see them live in 1-2 minutes!

---

*Made with ❤️ for hackathon teams*
