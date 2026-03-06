# 👥 Team Collaboration Guide - Chakravyuh 2.0

## Private GitHub Repository Setup

Your forensic dashboard is ready for **secure team collaboration** with a **private GitHub repository**.

---

## 🔒 Step 1: Create Private GitHub Repo (2 minutes)

### Using GitHub CLI (Recommended)

```bash
# 1. Install GitHub CLI (one-time)
# Windows:
winget install --id GitHub.cli

# Mac:
brew install gh

# Linux:
sudo apt install gh

# 2. Login to GitHub (opens browser)
gh auth login
# Follow prompts to authorize

# 3. Create PRIVATE repo and push code
gh repo create chakravyuh-forensic-frontend --private --push

# DONE! Your private repo is created and code is uploaded! 🎉
```

### Manual Setup (No CLI)

```bash
# 1. Go to github.com → Click "+" → "New repository"
# 2. Name: chakravyuh-forensic-frontend
# 3. Description: AI Forensic Evidence Verification Engine
# 4. IMPORTANT: Select "Private" (not public)
# 5. Click "Create repository"

# 6. Back in terminal:
git remote add origin https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
git branch -M main
git push -u origin main

# DONE! 🎉
```

---

## 👥 Step 2: Add Team Members (30 seconds)

### Invite Teammates

```bash
# 1. Go to your GitHub repo
# 2. Click "Settings" → "Collaborators"
# 3. Click "Add people"
# 4. Enter teammate GitHub usernames:
#    - teammate1
#    - teammate2
#    - teammate3
# 5. Select permission: "Write" (they can push code)
# 6. Click "Add [name] to this repository"
# 7. They get email invite → Accept → Ready to work!
```

### What Teammates See
- Email invite from GitHub
- Link to repository
- "Accept invitation" button
- Once accepted, they can clone and work

---

## 🔄 Step 3: Team Workflow

### First Time Setup (Each Teammate)

```bash
# 1. Accept GitHub invite (via email)

# 2. Clone the repository
git clone https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
cd chakravyuh-forensic-frontend

# 3. Verify you're on main branch
git branch
# Should show: * main

# 4. You're ready to work! 🎉
```

### Daily Workflow (Everyone)

```bash
# Morning: Get latest team changes
git pull origin main

# Work: Make changes in Kiro/VSCode
# - Edit index.html
# - Update styles.css
# - Modify app.js
# - etc.

# Evening: Push your work to team
git add .
git commit -m "feat: Updated heatmap animation"
git push origin main

# Your changes are now visible to the team! 🎉
```

---

## 📋 Git Workflow Best Practices

### Commit Messages (Clear & Descriptive)

```bash
# Good commit messages:
git commit -m "feat: Add heatmap overlay to deepfake cards"
git commit -m "fix: Resolve drag-drop animation stutter"
git commit -m "docs: Update README with API guide"
git commit -m "style: Improve mobile responsiveness"
git commit -m "refactor: Simplify hash verification"

# Bad commit messages:
git commit -m "update"
git commit -m "fix stuff"
git commit -m "asdf"
```

### Pull Before Push

```bash
# ALWAYS pull before pushing
git pull origin main
# Make your changes
git add .
git commit -m "your message"
git push origin main
```

### Feature Branches (Optional but Recommended)

```bash
# For big features, create a branch
git checkout -b feature/new-tab
# Make changes
git add .
git commit -m "feat: Add new analysis tab"
git push origin feature/new-tab

# Create Pull Request on GitHub
# Team reviews → Merge to main
```

---

## 🚨 Handling Conflicts

### If Two People Edit Same File

```bash
# Person A pushes first
git push origin main  # ✅ Success

# Person B tries to push
git push origin main  # ❌ Conflict!

# Person B must pull first
git pull origin main
# Git shows conflicts in files
# Edit files to resolve conflicts
# Then:
git add .
git commit -m "Resolved merge conflict"
git push origin main  # ✅ Success
```

### Avoiding Conflicts

1. **Communicate** - Tell team what you're working on
2. **Pull often** - `git pull origin main` frequently
3. **Commit small** - Small, focused commits
4. **Push often** - Push daily, not weekly

---

## 📊 Team Collaboration Checklist

### Setup (One-time)
- [ ] Create private GitHub repo
- [ ] Add all team members as collaborators
- [ ] Each teammate accepts invite
- [ ] Each teammate clones repo locally

### Daily
- [ ] Pull latest changes: `git pull origin main`
- [ ] Make changes in Kiro/VSCode
- [ ] Commit with clear message: `git commit -m "..."`
- [ ] Push to team: `git push origin main`

### Before Hackathon Demo
- [ ] All code committed and pushed
- [ ] No uncommitted changes
- [ ] Latest version on GitHub
- [ ] Live demo deployed (Netlify)

---

## 🎯 For Hackathon Judges

### What to Show

```
"We're using private GitHub for secure team collaboration.
4 developers pushing code in real-time.
Live demo deployed separately on Netlify for judges."
```

### Links to Share

```
Private GitHub: github.com/YOURUSERNAME/chakravyuh-forensic-frontend
(Judges won't see this - it's private)

Live Demo: https://chakravyuh-forensic.netlify.app
(Judges see this - it's public)
```

### Why Private?
- ✅ Protects your code
- ✅ Only team can see it
- ✅ Professional for enterprise
- ✅ Judges see live demo, not code

---

## 🌐 Deploy Live Demo (Separate from Private Code)

### Option 1: Netlify (Recommended)

```bash
# 1. Export your project
# Kiro → File → Export → Download ZIP

# 2. Go to netlify.com/drop
# 3. Drag ZIP file → Drop
# 4. Instant live URL! 🎉

# Share this URL with judges:
# https://chakravyuh-forensic.netlify.app
```

### Option 2: GitHub Pages (Public Repo)

```bash
# Create separate PUBLIC repo for live demo
gh repo create chakravyuh-forensic-demo --public --push

# Enable GitHub Pages
# Settings → Pages → Deploy from main

# Live URL:
# https://YOURUSERNAME.github.io/chakravyuh-forensic-demo
```

---

## 📞 Team Communication

### Use GitHub Issues for Discussion

```bash
# 1. Go to repo → Issues
# 2. Click "New issue"
# 3. Title: "Add voice clone detection"
# 4. Description: Details about the feature
# 5. Assign to teammate
# 6. Team discusses in comments
# 7. Close when done
```

### Use GitHub Discussions (Optional)

```bash
# 1. Go to repo → Discussions
# 2. Start discussion: "Best practices for animations"
# 3. Team shares ideas
# 4. Reference in commits
```

---

## 🔐 Security Best Practices

### What NOT to Commit

```bash
# Never commit these:
.env                    # Environment variables
.env.local              # Local secrets
node_modules/           # Dependencies
dist/                   # Build outputs
*.log                   # Log files
.DS_Store               # OS files
```

### Already Configured

Your `.gitignore` already excludes these! ✅

---

## 📈 Monitoring Team Progress

### View Commit History

```bash
# See all commits
git log --oneline

# See commits by person
git log --oneline --author="teammate1"

# See commits today
git log --oneline --since="today"

# See commits in last week
git log --oneline --since="1 week ago"
```

### View Contributors

```bash
# See who contributed
git shortlog -sn

# See detailed stats
git log --stat
```

---

## 🆘 Common Team Issues

| Issue | Solution |
|-------|----------|
| "Permission denied" | Make sure you're added as collaborator |
| "Merge conflict" | Pull latest, resolve conflicts, push |
| "Can't push" | Run `git pull origin main` first |
| "Lost changes" | Check `git reflog` to recover |
| "Wrong branch" | Run `git checkout main` |

---

## 📋 Team Instructions (Send to Teammates)

**Copy-paste this to your team:**

```
🎉 Welcome to Chakravyuh 2.0 Team!

Your GitHub invite is ready. Here's how to get started:

1. Accept GitHub invite (check your email)

2. Clone the repository:
   git clone https://github.com/YOURUSERNAME/chakravyuh-forensic-frontend.git
   cd chakravyuh-forensic-frontend

3. Daily workflow:
   git pull origin main              # Get latest
   # Make changes in Kiro/VSCode
   git add .
   git commit -m "your message"
   git push origin main              # Share with team

4. Questions? Check TEAM_COLLABORATION.md in the repo

Let's build something amazing! 🚀
```

---

## 🎯 Your Next Steps

### Immediate (Today)
1. ✅ Create private GitHub repo
2. ✅ Add team members
3. ✅ Each teammate clones repo
4. ✅ Test workflow with one change

### This Week
1. ✅ Team makes changes
2. ✅ Everyone pushes/pulls
3. ✅ Deploy live demo (Netlify)
4. ✅ Prepare for hackathon

### Hackathon Day
1. ✅ Final changes pushed
2. ✅ Live demo working
3. ✅ Share links with judges
4. ✅ Celebrate! 🎉

---

## 🏆 Why Private Repository?

### Benefits
- ✅ **Security**: Only team sees code
- ✅ **Professional**: Enterprise standard
- ✅ **Privacy**: Protect your ideas
- ✅ **Control**: Decide who accesses
- ✅ **Collaboration**: Team works together

### For Judges
- ✅ Show live demo (public)
- ✅ Explain private repo workflow
- ✅ Demonstrate Git collaboration
- ✅ Judges impressed by professionalism

---

## 📚 Resources

- [GitHub Docs](https://docs.github.com)
- [Git Cheat Sheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
- [GitHub CLI](https://cli.github.com)
- [Netlify Deploy](https://netlify.com/drop)

---

## ✅ Final Checklist

- [ ] Private GitHub repo created
- [ ] Team members added as collaborators
- [ ] Each teammate accepted invite
- [ ] Each teammate cloned repo
- [ ] Test workflow: pull → change → commit → push
- [ ] Live demo deployed (Netlify)
- [ ] Links ready for judges
- [ ] Team communication established

---

## 🚀 You're Ready for Team Collaboration!

Your private GitHub repository is set up for:
- ✅ Secure code storage
- ✅ Real-time team collaboration
- ✅ Professional Git workflow
- ✅ Hackathon-ready setup

**Let's build and win! 🏆**

---

*Chakravyuh 2.0 - AI Forensic Evidence Verification Engine*
*Built for secure team collaboration*

*Last Updated: March 6, 2026*
