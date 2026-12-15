# 🧭 Git Commands Cheat Sheet

> Replace example filenames, branch names, URLs, and commit IDs with your actual values. Do not type angle-bracket placeholders.

## 🚀 Repository setup

### Initialize or clone

```bash
git init
git clone <repository-url>
```

### Check status

```bash
git status
git status -sb
```

## 📝 Staging and commits

```bash
git add API.txt
git add gitcommands.txt
git add .                    # Stage changes in the current directory and below
git add -A                   # Stage all repository changes

git commit -m "Add Git commands"
git commit --amend           # Edit the last local commit; avoid on shared history
```

## ☁️ Remotes and pushing

```bash
git push
git push -u origin feature/my-branch

git pull
git pull --ff-only origin main

git fetch origin
git fetch --all --prune
```

## 🌿 Branches

```bash
git branch
git branch -a
git branch feature/my-branch
git branch -d feature/my-branch
git branch --show-current

# Switch branches
git switch main
git switch feature/my-branch
git switch -c feature/my-branch
git switch -                 # Switch to the previous branch

# Older checkout alternatives
git checkout main
git checkout -b feature/my-branch
git checkout -- API.txt     # Discard unstaged changes to this file
```

## 🔀 Merge and rebase

```bash
git switch main
git merge feature/my-branch
git merge --abort

git switch feature/my-branch
git fetch origin
git rebase origin/main
git rebase --continue
git rebase --abort
```

> [!WARNING]
> Avoid rebasing commits that have already been shared without coordination.

## 📜 History and differences

```bash
git log
git log --oneline
git log --oneline --graph --all
git log -- API.txt

git diff                    # Unstaged tracked changes
git diff --staged           # Staged changes
git diff main...HEAD        # Changes since the common ancestor
git diff -- API.txt

git show HEAD
git show <commit-id>
```

## 📦 Stash

```bash
git stash push -m "Work in progress"
git stash push -u -m "Include untracked files"
git stash list
git stash show -p
git stash apply             # Restore and retain the stash
git stash pop               # Restore and remove the stash if successful
```

## ↩️ Reset and revert

```bash
git reset HEAD -- API.txt   # Unstage, preserve working changes
git reset --soft HEAD~1     # Undo commit, keep changes staged
git reset --mixed HEAD~1    # Undo commit, keep changes unstaged

git revert <commit-id>
git revert --abort
```

> [!CAUTION]
> Do not reset shared history without coordination.

## 🍒 Cherry-pick

```bash
git cherry-pick <commit-id>
git cherry-pick --continue
git cherry-pick --abort
```

## 🏷️ Tags

```bash
git tag
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

## 🛠️ Additional important commands

### Restore and reflog

```bash
git restore --staged API.txt
git restore API.txt          # Warning: discards unstaged tracked changes

git reflog
git branch recovery <commit-id>
```

### Remotes

```bash
git remote -v
git remote add origin <repository-url>
git remote show origin
```

### Remove or rename tracked files

```bash
git rm API.txt               # Remove and stage deletion
git rm --cached API.txt      # Untrack, retain the local copy
git mv API.txt api_notes.txt
```

### Blame and configuration

```bash
git blame API.txt

git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --list
```

### Help

```bash
git help add
git help branch
git help commit
```

## 🍎 Mac terminal commands

```bash
pwd                           # Show current directory
ls                            # List files
ls -la                        # List all files including hidden files
cd Yourdoomsday               # Enter the repository folder
cd ..                         # Go to the parent folder
touch gitcommands.txt         # Create an empty file if absent
open -a TextEdit gitcommands.txt
code .                        # Open the folder in VS Code if installed
find . -iname 'api.txt'       # Search current folder and subfolders
```

## 🔄 Daily workflow

> Assumes a cloned repository, clean working tree, and `main` as the base. Follow your company's actual branch and deployment policy.

```bash
git status
git switch main
git pull --ff-only origin main
git switch -c feature/update-snowflake-view
```

Edit SQL in VS Code and test it in Snowflake DEV.

```bash
git status
git diff
git add employee_view.sql
git diff --staged
git commit -m "Update employee view"
git push -u origin feature/update-snowflake-view
```

Open GitHub and raise a pull request. Obtain approval and follow the Jenkins deployment procedure.

## 🧯 Troubleshooting

### Missing file

```text
fatal: pathspec 'API.txt' did not match any files
```

```bash
pwd
ls -la
git status
find . -iname 'api.txt'
```

Make sure the file exists, is saved, and is in the correct location. If it is inside `notes/`:

```bash
git add notes/API.txt
```

### Merge conflict

```bash
git status
# Open conflicted files and resolve conflict markers.
git add <resolved-file>
git merge --continue       # If merging
git rebase --continue       # If rebasing
```

### Undo accidental staging

```bash
git restore --staged API.txt
```

### Temporarily switch tasks

```bash
git stash push -u -m "Current task"
git switch main
# Return to the original branch before applying the stash.
git stash pop
```

## ☠️ Dangerous commands

> [!CAUTION]
> Do not run these commands blindly.

```bash
git reset --hard              # Discards staged and unstaged tracked changes
git clean -fd                 # Deletes untracked files and directories
git push --force              # Can overwrite remote branch history
git branch -D <branch-name>   # Force-deletes a branch
```

### Safer alternatives

```bash
git clean -nd                 # Preview files that would be deleted
```

Prefer `git revert` for commits already shared with a team.
