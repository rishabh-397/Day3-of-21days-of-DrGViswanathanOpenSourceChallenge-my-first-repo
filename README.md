# Day 3 of 21 Days of Dr. G Viswanathan Open Source Challenge

This repository documents how I created my first GitHub repository and pushed it *entirely from the command line (CLI)*.

---

## 🚀 Steps I Followed

### 1. Navigate to Desktop (OneDrive path was required on my system)
cd C:\Users\OMEN\OneDrive\Desktop

### 2. Create a new folder for the repo
mkdir my-first-repo  
cd my-first-repo

### 3. Initialize Git
git init

### 4. Create and add first file
echo "Hello GitHub" > file.txt  
git add file.txt

### 5. Commit the file
git commit -m "First commit"

### 6. Connect local repo to GitHub remote
git remote add origin https://github.com/rishabh-397/Day3-of-21days-of-DrGViswanathanOpenSourceChallenge-my-first-repo.git  
git remote -v

### 7. Rename branch and push
git branch -M main  
git push -u origin main

---

## ✅ Status
- Local repository initialized  
- First file (file.txt) added and committed  
- Repository linked with GitHub remote  
- Code successfully pushed to GitHub  

---

## 🔑 Important Rule
Never use the GitHub UI to upload code. Always use:
git add .  
git commit -m "message"  
git push


Dsay 4
Objective:
Learn how to create and switch between branches, make changes and commit them, merge branches and resolve merge conflicts, and push changes to a remote repository.

Steps Followed:

1. Navigate to Local Repository:
cd C:\Users\OMEN\OneDrive\Desktop/my-first-repo
Check the current status:
git status
Output: On branch main, nothing to commit, working tree clean.


2. Create a New Branch:
Create and switch to a new branch called feature-branch:
git checkout -b feature-branch


3. Make Changes in feature-branch:
Edit file.txt using Notepad:
notepad file.txt
Add and commit changes:
git add file.txt
git commit -m "Update file.txt in feature branch"


4. Switch Back to Main Branch:
git checkout main
Edit the same file file.txt differently:
notepad file.txt
Add and commit changes:
git add file.txt
git commit -m "Update file.txt in main branch"


5. Merge Feature Branch into Main:
git merge feature-branch
Output: Merge conflict detected in file.txt
Resolve conflict manually in file.txt using Notepad, then:
git add file.txt
git commit -m "Resolve merge conflict between main and feature-branch"


6. Push Changes to Remote Repository:
git push origin main
Error: Updates rejected because remote contains work that you do not have locally
Rebase your local branch on top of the remote:
git pull --rebase origin main
Resolve any rebase conflicts in file.txt, then:
git add file.txt
git rebase --continue
Finally, push successfully:
git push origin main



Notes / Tips:

Always pull or rebase before pushing to avoid non-fast-forward errors

Merge conflicts happen when the same lines are changed in different branches

Resolve conflicts manually, mark them resolved using git add, then commit or continue rebase

Use descriptive commit messages to keep track of changes

Practice creating small conflicts to understand merging better
