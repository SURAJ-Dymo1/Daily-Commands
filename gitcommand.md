Here’s a **practical, day-to-day Git command list** that **MLOps / DevOps engineers actually use**, not the theoretical stuff.
If you master **~25 commands**, you’re solid for **real work + interviews**.

---

## 🧠 1️⃣ Basic Setup (One-time / Rare)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --list
```

---

## 📂 2️⃣ Repository Basics (Daily)

```bash
git init                 # initialize repo
git clone <repo_url>     # clone repository
git status               # check file status (MOST USED)
git log                  # commit history
git log --oneline --graph --all
```

---

## 📄 3️⃣ Working with Files (VERY COMMON)

```bash
git add file.txt         # stage file
git add .                # stage all changes
git restore file.txt     # discard local changes
git restore --staged file.txt
```

---

## ✅ 4️⃣ Commit Workflow (EVERY DAY)

```bash
git commit -m "message"
git commit -am "quick commit"   # tracked files only
```

💡 **Golden rule**:

> Commit small, logical changes

---

## 🌿 5️⃣ Branching (CORE SKILL)

```bash
git branch               # list branches
git branch new-branch
git checkout branch-name
git checkout -b new-branch
git switch branch-name
git switch -c new-branch
```

Delete branch:

```bash
git branch -d branch-name
git branch -D branch-name   # force delete
```

---

## 🔀 6️⃣ Merging & Rebasing (CRITICAL)

### Merge

```bash
git merge feature-branch
```

### Rebase (used in clean history)

```bash
git rebase main
```

Abort merge/rebase:

```bash
git merge --abort
git rebase --abort
```

---

## 🌐 7️⃣ Remote Repositories (Daily in Teams)

```bash
git remote -v
git fetch
git pull
git pull origin main
git push
git push origin branch-name
```

First push:

```bash
git push -u origin branch-name
```

---

## 🔍 8️⃣ Diff & Inspection (DEBUGGING)

```bash
git diff                  # unstaged changes
git diff --staged         # staged changes
git show <commit_id>
```

---

## 🧹 9️⃣ Undo Mistakes (EXTREMELY IMPORTANT)

### Undo last commit (keep changes)

```bash
git reset --soft HEAD~1
```

### Undo last commit (discard changes)

```bash
git reset --hard HEAD~1
```

### Revert commit (SAFE for shared branches)

```bash
git revert <commit_id>
```

---

## 🧯 🔥 1️⃣0️⃣ Stash (SAVES YOU DAILY)

```bash
git stash
git stash list
git stash apply
git stash pop
git stash drop
```

---

## 🏷️ 1️⃣1️⃣ Tags (Releases)

```bash
git tag v1.0.0
git tag
git push origin v1.0.0
git push --tags
```

---

## 🚫 1️⃣2️⃣ .gitignore (MUST KNOW)

```bash
# .gitignore
.env
__pycache__/
node_modules/
*.log
```

Remove tracked ignored files:

```bash
git rm -r --cached .
git add .
git commit -m "Fix gitignore"
```

---

## ⚠️ 1️⃣3️⃣ Conflict Resolution (REAL WORLD)

```bash
git status
# fix conflicts manually
git add .
git commit
```

---

## 🎯 1️⃣4️⃣ MOST IMPORTANT COMMANDS (MEMORIZE THIS)

```bash
git status
git add .
git commit -m ""
git pull
git push
git checkout -b
git merge
git stash
git log --oneline
git diff
```

---

## 🧠 How Git is used in **MLOps / DevOps**

* CI/CD pipeline triggers
* Infra as Code (Terraform, Helm, YAML)
* Rollbacks using tags
* Feature flags & hotfix branches
* GitOps workflows (ArgoCD / Flux)

---

## 🚀 Want next?

I can explain:

* **Git branching strategy** (GitFlow vs Trunk-based)
* **Git mistakes & recovery**
* **Git for Kubernetes & CI/CD**
* **Interview Git questions**

Just tell me 👍

# -----------------------CODE PUSH Command--------------
Here’s the **clean, correct way to push existing local code to a Git repository** (this is a **very common DevOps/MLOps task**).

---

## ✅ Case 1: Local code exists, repo already created on GitHub/GitLab

### 1️⃣ Go to your project directory

```bash
cd /path/to/your/project
```

---

### 2️⃣ Initialize Git (if not already)

```bash
git init
```

---

### 3️⃣ Add files

```bash
git add .
```

---

### 4️⃣ Commit

```bash
git commit -m "Initial commit"
```

---

### 5️⃣ Add remote repository

```bash
git remote add origin https://github.com/USERNAME/REPO_NAME.git
```

Check:

```bash
git remote -v
```

---

### 6️⃣ Push to remote repo

```bash
git branch -M main
git push -u origin main
```

🎯 `-u` sets upstream (future `git push` works without args)

---

## ✅ Case 2: Local repo already exists, just connect & push

```bash
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
```

---

## ⚠️ Common Errors & Fixes

### ❌ Error: remote origin already exists

```bash
git remote remove origin
git remote add origin <repo_url>
```

---

### ❌ Error: rejected – non-fast-forward

(remote has README/license)

```bash
git pull origin main --allow-unrelated-histories
git push origin main
```

---

### ❌ Error: main vs master

```bash
git branch
git branch -M main
```

---

## 🔐 Using SSH instead of HTTPS (Recommended)

### 1️⃣ Generate SSH key

```bash
ssh-keygen -t ed25519 -C "you@email.com"
```

### 2️⃣ Add key to GitHub/GitLab

```bash
cat ~/.ssh/id_ed25519.pub
```

### 3️⃣ Use SSH URL

```bash
git remote add origin git@github.com:USERNAME/REPO_NAME.git
git push -u origin main
```

---

## 🧠 Best Practices (Important)

* Add `.gitignore` before first commit
* Never push secrets (`.env`, credentials)
* Small commits, clear messages
* Use branches for features

---

## 🧪 Quick Checklist (Memory Aid)

```bash
git init
git add .
git commit -m "init"
git remote add origin <url>
git push -u origin main
```

---

If you want, I can also show:

* pushing **Dockerized projects**
* pushing **Kubernetes manifests**
* **undoing a wrong push**
* **GitHub Actions setup**

Just tell me 👍

