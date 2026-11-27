# Indian Information Portal

This repository contains the portal frontend in `FRONT_END/` and the Node.js
API in `BACK_END/`.

GitHub repository: https://github.com/murthy1432/indian-information-portal

## Open Git in Windows Terminal

1. Open **Windows Terminal** or **PowerShell**.
2. Move to the project folder. Quotes are needed because the path contains
   spaces:

   ```powershell
   cd "C:\Users\ADMIN\Desktop\UM PROJECTS\INDIAN INFORMATION PORTAL"
   ```

3. Check that you are in the repository and see which files have changed:

   ```powershell
   git status
   ```

If Git says this is not a repository, check the folder path. To get a fresh
copy instead, clone the repository:

```powershell
cd "$HOME\Desktop"
git clone https://github.com/murthy1432/indian-information-portal.git
cd .\indian-information-portal
```

## Add or update files and folders

Copy or create files inside the project folder, then check what Git sees:

```powershell
git status
```

Git tracks files, not empty folders. Add at least one file to a new folder for
the folder to appear on GitHub. Stage all additions, edits, and deletions:

```powershell
git add -A
git status
```

Review the staged file list before committing. Then save the changes in Git and
upload them to GitHub:

```powershell
git commit -m "Describe your changes"
git push
```

For example:

```powershell
git commit -m "Update sacred sites page"
git push
```

The project is already connected to GitHub, so ordinary updates do not need a
new remote or a new repository.

## Upload a particular file or folder

From the project root, stage only the path you want to upload:

```powershell
git add -- "FRONT_END\new-folder"
git status
git commit -m "Add new frontend files"
git push
```

Replace the example path with the actual file or folder. Paths are relative to
the project root. Use quotes if a path contains spaces.

## Delete files or folders

To delete one tracked file and stage that deletion:

```powershell
git rm -- "FRONT_END\old-page.html"
git status
git commit -m "Remove old page"
git push
```

To delete a tracked folder and everything in it from the repository:

```powershell
git rm -r -- "FRONT_END\old-folder"
git status
git commit -m "Remove old frontend folder"
git push
```

Review the exact path carefully before running a deletion command. `git rm`
removes the selected tracked files from your working folder as well as staging
their removal. Do not use broad paths or wildcards unless you intend to remove
every matching file.

## If your local files overlap with changes on GitHub

Before starting work, get the latest changes:

```powershell
git pull --rebase
```

If Git reports a conflict, it will name the affected files.

1. Check the conflicted paths:

   ```powershell
   git status
   ```

2. Open each conflicted file in Visual Studio Code. Look for conflict markers:

   ```text
   <<<<<<<
   your local changes
   =======
   changes from GitHub
   >>>>>>>
   ```

3. Edit the file to keep the correct content from both versions, and remove all
   conflict markers. Save the file.
4. Mark the conflict as resolved and continue:

   ```powershell
   git add -- "path\to\resolved-file"
   git rebase --continue
   ```

5. If another conflict appears, repeat these steps. When the rebase completes,
   upload the changes:

   ```powershell
   git push
   ```

If you want to cancel the in-progress rebase and return to how things were
before the pull, run:

```powershell
git rebase --abort
```

Do not run `git push --force` to get around a conflict. It can overwrite
changes already on GitHub.

## Undo or inspect changes

Before committing, inspect the changes:

```powershell
git diff
git diff --staged
```

To unstage a file while keeping its local edits:

```powershell
git restore --staged -- "path\to\file"
```

Avoid `git reset --hard` and `git clean -fd`: they can permanently discard
local work or untracked files.

## Keep credentials private

Never upload passwords, API keys, database connection strings, or private
environment files. This repository ignores backend `.env` files and files
matching `BACK_END/*credentials*.env`. Keep real credentials in your local
environment and configure them privately on any server where you deploy the
backend.

If a secret was ever committed, deleting the file in a later commit does not
remove it from Git history. Revoke or rotate that secret immediately.

## GitHub is not the application server

GitHub stores this project's source code. GitHub Pages can host static frontend
files, but it does not run the Node.js API in `BACK_END/SERVER.js` or provide
the MongoDB database. The API and database need to be deployed separately for
the complete portal to work online.
