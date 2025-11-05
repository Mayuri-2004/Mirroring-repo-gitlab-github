#  Repository Mirroring: GitLab → GitHub

This project demonstrates how to **mirror a GitLab repository to GitHub** automatically.  
It helps in keeping both repositories synchronized — every push to GitLab will be reflected in GitHub.

---

##  Overview

Repository mirroring is useful when:
- You want to keep a **backup of your GitLab project** on GitHub.
- You need to **share code publicly** while maintaining a private GitLab repo.
- You want to **migrate from GitLab to GitHub** easily.

---
##  Types of Repository Mirroring

### 1. **Push Mirroring**
Push mirroring automatically pushes commits from your **source repository (GitLab)** to a **target repository (GitHub)**.

### 2. **Pull Mirroring**
Pull mirroring allows a repository (e.g., GitLab) to **pull updates** automatically from another repository (e.g., GitHub).

---
##  Project Steps

Follow these steps to mirror your GitLab repository to GitHub successfully:
### **Step 1: Create Repositories**
1. Create a repository on **GitLab**

 ![](./image/gitlab%20repo.png)

 ---
2. Create a repository on **GitHub**

![](./image/github%20repo.png)

### **Step 2: Create Personal Access Token**
- GitHub → Settings → Developer settings →Personal access tokens → Generate new token

- Grant all permissions/Scopes

![](./image/token.png)

---
### **Step 3: Create a Mirroring Repository**
Set up your project to automatically push or pull changes to/from another repository. Branches, tags, and commits will be synced automatically.

- Open your project → Settings → Repository → Mirroring repositories.

- Click mirror repository
- For Git repository URL use the HTTPS push URL in this form: 
https://<GITHUB_USERNAME>@github.com/<GITHUB_USERNAME>/<GITHUB_REPO>.git
- When prompted for a password, paste the GitHub access token and save

![](./image/mirror%20repo.png)

---
### **Step 4: Create a new file on GitLab and commit it**
- Create a new file (index.html)
- Commit and Push on GitLab

![](./image/gitlab%20index%20file.png)

---
### **Step 5: Verify the Mrroring**
- Automatically index.html file is synchronized to GitHub repository.

![](./image/github%20indexfile.png)

---
## Conclusion
With these steps, you can easily mirror your GitLab repository to GitHub — either manually or automatically.
This ensures that your work is safely backed up, shared, and synced across both platforms.

---