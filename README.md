# Spaxel-RND Developer Onboarding Guide

Welcome to the **spaxel-rnd** GitHub organization. This guide walks you through everything you need to start contributing code.

> ⚠️ **IMPORTANT — Repository Privacy**
> All project repositories under `spaxel-rnd` must be created as **PRIVATE**.
> Never create or push code to a public repository unless the team lead explicitly authorizes it.
> Source code, business logic, configs, and credentials must never be exposed publicly.

---

## 1. Prerequisites

Before you start, install/setup the following:

| Tool | Link |
|------|------|
| Git | https://git-scm.com/downloads |
| GitHub account | https://github.com/signup |
| Code editor (VS Code recommended) | https://code.visualstudio.com/ |

After installing Git, verify it works:
```bash
git --version
```

---

## 2. Accept the Collaborator Invitation

1. Check your email for an invite from **spaxel-rnd** (or visit https://github.com/spaxel-rnd).
2. Click **Accept invitation**.
3. You should now see the repository under https://github.com/spaxel-rnd.

---

## 3. One-Time Git Configuration

Set your identity (this name + email will appear on every commit you make):

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"
```

Verify:
```bash
git config --global --list
```

---

## 4. Authenticate with GitHub

GitHub no longer accepts password login over HTTPS. Choose **one** option:

### Option A — Personal Access Token (easiest)
1. Go to https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Select scopes: `repo` (full control)
4. Copy the token — **save it somewhere safe**, you won't see it again
5. When git asks for a password while pushing, **paste the token instead**

### Option B — SSH Key (recommended for long-term)
```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
# Press Enter for default location, optionally set a passphrase
```
Then copy your public key:
```bash
# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub
```
Paste it at https://github.com/settings/keys → **New SSH key**.

---

## 5. Clone the Repository

Replace `<repo-name>` with the actual repository name your team lead gives you.

```bash
# HTTPS
git clone https://github.com/spaxel-rnd/<repo-name>.git

# OR SSH
git clone git@github.com:spaxel-rnd/<repo-name>.git

cd <repo-name>
```

---

## 6. Branch Strategy (IMPORTANT — Read Carefully)

We use **two protected long-lived branches**:

| Branch | Purpose | Who pushes |
|--------|---------|------------|
| `main` | Production code only — stable, deployed | Team lead only via PR merge |
| `dev`  | Ongoing development — your active work goes here | All developers via PR |

### Rules
- **Never push directly to `main`.** Production releases happen from `main`.
- **All your work goes through `dev`** via feature branches.
- For each task/feature, create a new branch off `dev`, then open a Pull Request back to `dev`.

### Switching to dev
```bash
git checkout dev
git pull origin dev
```

---

## 7. Daily Workflow — Step-by-Step

### Step 1 — Always start by pulling the latest `dev`
```bash
git checkout dev
git pull origin dev
```

### Step 2 — Create a feature branch
Use a clear, kebab-case name describing the work:
```bash
git checkout -b feature/login-page
# or
git checkout -b fix/payment-bug
# or
git checkout -b chore/update-deps
```

### Step 3 — Make your code changes
Edit files in your editor. Then check what changed:
```bash
git status            # see which files changed
git diff              # see the actual code changes
```

### Step 4 — Stage your changes
```bash
git add .                         # stage everything changed
# or stage specific files:
git add src/login.js src/auth.js
```

### Step 5 — Commit with a clear message
```bash
git commit -m "Add login form validation"
```
**Good commit messages:**
- `Add user login form`
- `Fix payment gateway timeout`
- `Update README with setup steps`

**Bad commit messages:**
- `update`
- `fix bug`
- `wip`

### Step 6 — Push your branch to GitHub
First time pushing this branch:
```bash
git push -u origin feature/login-page
```
After that, just:
```bash
git push
```

### Step 7 — Open a Pull Request
1. Go to https://github.com/spaxel-rnd/<repo-name>
2. Click **Compare & pull request**
3. **Base branch:** `dev`  &nbsp;&nbsp; **Compare branch:** `feature/login-page`
4. Add a clear title + description (what you changed and why)
5. Click **Create pull request**
6. Wait for review, address feedback, get it merged

### Step 8 — Clean up after merge
```bash
git checkout dev
git pull origin dev
git branch -d feature/login-page    # delete local branch
```

---

## 8. Required Files in Every Repository

**Every repo you push must contain a `README.md` (and a `DEPLOYMENT.md` if applicable).** No exceptions.

### `README.md` template
```markdown
# Project Name

Short one-line description of what this app does.

## Tech Stack
- Language: e.g. Node.js 20.x / Python 3.11 / .NET 8
- Framework: e.g. NestJS / Angular / React
- Database: e.g. PostgreSQL 15

## Requirements
List every tool/runtime needed to run the app:
- Node.js >= 20.0.0
- npm >= 10
- PostgreSQL >= 15
- Redis >= 7
- Any other system dependency

## Installation
Step-by-step commands to get the app running locally:

\`\`\`bash
# 1. Clone the repo
git clone https://github.com/spaxel-rnd/<repo-name>.git
cd <repo-name>

# 2. Install dependencies
npm install

# 3. Setup environment variables
cp .env.example .env
# Edit .env with your local values

# 4. Run database migrations
npm run migrate

# 5. Start the app
npm run start:dev
\`\`\`

## Environment Variables
List every required env variable and what it does:
- `DATABASE_URL` — PostgreSQL connection string
- `JWT_SECRET` — secret used to sign JWTs
- `PORT` — port the server listens on (default 3000)

## Available Scripts
- `npm run start:dev` — start dev server with hot reload
- `npm run build` — build production bundle
- `npm test` — run unit tests

## Project Structure
Quick overview of important folders.
```

### `DEPLOYMENT.md` template (for deployable apps)
```markdown
# Deployment Guide

## Prerequisites on the server
- Ubuntu 22.04 / Windows Server / etc.
- Node.js 20.x installed
- PostgreSQL 15 installed and running
- Domain + SSL cert configured (if applicable)

## Build steps
\`\`\`bash
npm ci
npm run build
\`\`\`

## Run in production
\`\`\`bash
npm run start:prod
# or with PM2:
pm2 start dist/main.js --name spaxel-app
\`\`\`

## Required environment variables on server
(list them here)

## How to update / re-deploy
\`\`\`bash
git pull origin main
npm ci
npm run build
pm2 restart spaxel-app
\`\`\`
```

---

## 9. Essential Git Commands Cheat Sheet

### Looking around
```bash
git status                  # what changed in my working folder
git log --oneline -20       # last 20 commits
git branch                  # list local branches
git branch -a               # list all branches (local + remote)
git diff                    # unstaged changes
git diff --staged           # staged changes
```

### Working with branches
```bash
git checkout dev                    # switch to dev branch
git checkout -b feature/xyz         # create + switch to new branch
git branch -d feature/xyz           # delete local branch (safe)
git push origin --delete feature/xyz  # delete remote branch
```

### Syncing with remote
```bash
git fetch                   # download latest info, don't merge
git pull origin dev         # download + merge dev branch
git push                    # upload your commits
git push -u origin <branch> # push + track new branch
```

### Undoing things
```bash
git restore <file>          # discard unstaged changes in a file
git restore --staged <file> # unstage a file (keep changes)
git reset --soft HEAD~1     # undo last commit, keep changes staged
git revert <commit-hash>    # create a new commit that undoes a commit
```

### Stashing (save work without committing)
```bash
git stash                   # park your changes
git stash pop               # bring them back
git stash list              # see all stashes
```

### Updating your branch with latest dev
```bash
git checkout feature/xyz
git fetch origin
git merge origin/dev        # bring dev's latest into your branch
# resolve conflicts if any, then:
git push
```

---

## 10. Common Issues & Fixes

**"Permission denied" when pushing**
→ Confirm you've accepted the collab invite and your token/SSH key is set up.

**"Updates were rejected because the remote contains work..."**
→ Someone else pushed first. Run `git pull --rebase origin <branch>`, resolve conflicts, then push.

**Accidentally committed to the wrong branch**
→ Tell your team lead before doing anything; we'll help you fix it without losing work.

**Merge conflicts**
→ Open the conflicted files, look for `<<<<<<<` markers, decide which version to keep, save, then:
```bash
git add <file>
git commit
```

**`.env` or secrets accidentally pushed**
→ Tell the team lead **immediately**. Don't try to fix it alone — credentials need rotating.

---

## 11. Rules of the Road (Non-Negotiable)

1. ✅ **All project repositories MUST be created as PRIVATE.** Never create a public repo under spaxel-rnd unless the team lead explicitly approves it.
2. ✅ Always work on a feature branch off `dev` — never directly on `main` or `dev`
3. ✅ Pull before you start working: `git pull origin dev`
4. ✅ Write meaningful commit messages
5. ✅ Every repo must have a `README.md` with requirements + setup steps
6. ✅ Never commit `.env`, API keys, passwords, or `node_modules/` (use `.gitignore`)
7. ✅ Open a Pull Request to `dev` — do not merge your own PR without review
8. ❌ Never `git push --force` to shared branches
9. ❌ Never push directly to `main`
10. ❌ Never create a public repository — source code and IP must remain private

---

## 12. Need Help?

If you're stuck, **ask before guessing** — especially around:
- Merge conflicts you don't understand
- Anything involving force-push, reset, or rebase
- Pushing secrets / credentials by mistake

Welcome aboard!
