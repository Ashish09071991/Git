Bilkul bhai. Agar tum **Terraform + Azure DevOps + GitHub** wali profile me ho, to Git aur GitHub ka knowledge interview me bahut important hota hai.

# 1. Git aur GitHub kya hote hain?

### Git

Git ek **Version Control System (VCS)** hai.

Simple language me:

* Code me jo changes hote hain unka history maintain karta hai.
* Agar code kharab ho jaye to purana version restore kar sakte ho.
* Multiple developers ek hi project par kaam kar sakte hain.

### GitHub

GitHub ek online platform hai jahan Git repositories store hoti hain.

So:

**Git = Tool**
**GitHub = Cloud Platform**

Example:

```
Laptop (Git)
     |
     |
Push
     |
     v
GitHub Repository
```

---

# 2. Git Workflow (Most Important)

## Step 1: Initialize Repository

```bash
git init
```

Output:

```
Initialized empty Git repository
```

Current folder Git repository ban jayega.

---

## Step 2: Check Status

```bash
git status
```

Shows:

* Modified files
* New files
* Untracked files

---

## Step 3: Add Files to Staging Area

Single file:

```bash
git add main.tf
```

All files:

```bash
git add .
```

---

## Step 4: Commit Changes

```bash
git commit -m "Added resource group code"
```

Commit matlab snapshot lena.

Example:

```
Commit 1 -> RG Created
Commit 2 -> Storage Added
Commit 3 -> VNET Added
```

---

## Step 5: Connect GitHub Repository

```bash
git remote add origin <repository-url>
```

Example:

```bash
git remote add origin https://github.com/user/terraform-project.git
```

Check:

```bash
git remote -v
```

---

## Step 6: Push Code

```bash
git push -u origin main
```

Code GitHub par upload ho jayega.

---

# 3. Complete Real Workflow

Suppose Terraform code likha.

```bash
git init

git add .

git commit -m "Initial commit"

git remote add origin https://github.com/user/project.git

git push -u origin main
```

Daily work:

```bash
git add .
git commit -m "Added VNET"
git push
```

---

# 4. Branching Concept

Interview Favourite Question

Main branch:

```bash
main
```

Developer feature branch:

```bash
feature-vnet
```

Create branch:

```bash
git checkout -b feature-vnet
```

or

```bash
git switch -c feature-vnet
```

Check branches:

```bash
git branch
```

Switch branch:

```bash
git checkout main
```

---

# 5. Merge Concept

Feature complete hone ke baad:

```bash
git checkout main

git merge feature-vnet
```

Result:

```
main
 |
 +----feature-vnet
        |
      merged
```

---

# 6. Clone Repository

GitHub se project download karna:

```bash
git clone https://github.com/user/project.git
```

---

# 7. Pull Latest Changes

Server se latest code lana:

```bash
git pull origin main
```

---

# 8. Difference Between Pull and Push

| Command  | Purpose        |
| -------- | -------------- |
| git push | Local → GitHub |
| git pull | GitHub → Local |

Interview me bahut poocha jata hai.

---

# 9. Git Areas (Important)

```
Working Directory
       |
       v
git add
       |
       v
Staging Area
       |
       v
git commit
       |
       v
Local Repository
       |
       v
git push
       |
       v
GitHub Repository
```

Interview me diagram bana do to impress ho jate hain.

---

# 10. Most Important Git Commands

```bash
git init

git status

git add .

git commit -m "message"

git branch

git checkout branch-name

git checkout -b branch-name

git merge branch-name

git pull

git push

git clone url

git log
```

---

# Interview Questions & Answers

### Q1. What is Git?

**Answer:**
Git is a distributed version control system used to track code changes, maintain history, and enable collaboration among developers.

---

### Q2. What is GitHub?

**Answer:**
GitHub is a cloud-based platform that hosts Git repositories and provides collaboration features such as pull requests, code reviews, and branch management.

---

### Q3. Difference between Git and GitHub?

| Git                  | GitHub                      |
| -------------------- | --------------------------- |
| Version Control Tool | Repository Hosting Platform |
| Works locally        | Works on cloud              |
| Tracks changes       | Stores repositories         |

---

### Q4. What is a Commit?

**Answer:**
A commit is a snapshot of changes made to the repository at a specific point in time.

---

### Q5. What is a Branch?

**Answer:**
A branch is an independent line of development used to work on features or fixes without affecting the main codebase.

---

### Q6. What is Merge?

**Answer:**
Merge combines changes from one branch into another branch.

---

### Q7. What is Git Pull?

**Answer:**
Git pull fetches and merges the latest changes from the remote repository into the local repository.

---

### Q8. What is Git Push?

**Answer:**
Git push uploads local commits to the remote repository.

---

### Q9. What is Git Clone?

**Answer:**
Git clone creates a local copy of a remote repository.

---

### Q10. What is Merge Conflict?

**Answer:**
A merge conflict occurs when Git cannot automatically decide which changes to keep because the same file or line was modified differently in multiple branches.

---

# Terraform + Azure DevOps Interview Answer

Agar interviewer pooche:

**"How do you use Git in your Terraform project?"**

Answer:

> We maintain Terraform code in a Git repository. Developers create feature branches, make changes, and commit them locally. After testing, the code is pushed to GitHub or Azure Repos and a Pull Request is raised. Once reviewed and approved, the changes are merged into the main branch, which triggers the Azure DevOps pipeline to run Terraform Plan and Terraform Apply.

Ye answer DevOps interviews me bahut strong mana jata hai.

---

Agla step me main tumhe **GitHub par live Terraform project bana kar (init → add → commit → branch → merge → push)** complete hands-on example sikha sakta hoon, jaisa real company me use hota hai.

