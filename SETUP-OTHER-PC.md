# Sync work between your two PCs

Repo URL:
https://github.com/chris29945/gh-repo-create-my-project---private---confirm

Receiving PC folder (already cloned):
C:\Users\MONEY\Projects\gh-repo-create-my-project---private---confirm

---

## On your OTHER PC (the one with your files)

Open PowerShell in your project folder and run:

```powershell
cd "C:\path\to\your\project"

git init
git add .
git commit -m "Initial commit from work PC"

git branch -M main
git remote add origin https://github.com/chris29945/gh-repo-create-my-project---private---confirm.git
git push -u origin main
```

If the folder is already a git repo:

```powershell
git remote set-url origin https://github.com/chris29945/gh-repo-create-my-project---private---confirm.git
git push -u origin main
```

Before `git add .`, make sure secrets are not committed. Add `.env` to `.gitignore` if needed.

---

## Back on the RECEIVING PC (after push)

```powershell
cd C:\Users\MONEY\Projects\gh-repo-create-my-project---private---confirm
git pull
```

Then in Cursor: File → Open Folder → that folder.

---

## Daily habit (both PCs)

```
PC with changes:  git add . → git commit -m "what you changed" → git push
Other PC:         git pull
```

---

## Cursor chats (optional)

Chats do not sync automatically. Before leaving a PC:
Chat menu (⋯) → Export Chat → save into project folder → commit and push.

On the other PC, start a new chat and @ the exported .md file for context.

---

## Rename repo (optional)

Current name is long because the whole command became the repo name.
Rename at: GitHub → repo → Settings → General → Repository name

After rename, update the remote URL on both PCs:

```powershell
git remote set-url origin https://github.com/chris29945/NEW-NAME.git
```
