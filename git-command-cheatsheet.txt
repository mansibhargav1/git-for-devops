# Git Commands Guide for DevOps

This document contains commonly used Git commands with usage and
examples.

## 1. git init

Initialize a new Git repository.

**Usage**

``` bash
git init
```

**Example**

``` bash
mkdir project
cd project
git init
```

## 2. git clone

Download a repository from a remote server.

**Usage**

``` bash
git clone <repository-url>
```

**Example**

``` bash
git clone https://github.com/user/project.git
```

## 3. git status

Show the current state of the repository.

**Usage**

``` bash
git status
```

**Example**

``` bash
git status
```

## 4. git add

Add a file to the staging area.

**Usage**

``` bash
git add <file>
```

**Example**

``` bash
git add app.py
```

## 5. git add .

Add all files to the staging area.

**Usage**

``` bash
git add .
```

**Example**

``` bash
git add .
```

## 6. git commit

Save changes to the repository.

**Usage**

``` bash
git commit -m "message"
```

**Example**

``` bash
git commit -m "Added feature"
```

## 7. git log

Show commit history.

**Usage**

``` bash
git log
```

**Example**

``` bash
git log
```

## 8. git log --oneline

Show short commit history.

**Usage**

``` bash
git log --oneline
```

**Example**

``` bash
git log --oneline
```

## 9. git branch

List all branches.

**Usage**

``` bash
git branch
```

**Example**

``` bash
git branch
```

## 10. git branch `<name>`{=html}

Create a new branch.

**Usage**

``` bash
git branch feature-login
```

**Example**

``` bash
git branch dev
```

## 11. git checkout

Switch to another branch.

**Usage**

``` bash
git checkout <branch>
```

**Example**

``` bash
git checkout dev
```

## 12. git checkout -b

Create and switch to new branch.

**Usage**

``` bash
git checkout -b <branch>
```

**Example**

``` bash
git checkout -b feature-api
```

## 13. git switch

Switch branches (modern command).

**Usage**

``` bash
git switch <branch>
```

**Example**

``` bash
git switch main
```

## 14. git merge

Merge another branch.

**Usage**

``` bash
git merge <branch>
```

**Example**

``` bash
git merge dev
```

## 15. git rebase

Reapply commits on top of another branch.

**Usage**

``` bash
git rebase <branch>
```

**Example**

``` bash
git rebase main
```

## 16. git remote -v

Show remote repositories.

**Usage**

``` bash
git remote -v
```

**Example**

``` bash
git remote -v
```

## 17. git remote add

Add remote repository.

**Usage**

``` bash
git remote add origin <url>
```

**Example**

``` bash
git remote add origin https://github.com/user/project.git
```

## 18. git push

Upload commits to remote.

**Usage**

``` bash
git push origin main
```

**Example**

``` bash
git push origin dev
```

## 19. git pull

Fetch and merge remote changes.

**Usage**

``` bash
git pull origin main
```

**Example**

``` bash
git pull origin dev
```

## 20. git fetch

Download remote changes without merging.

**Usage**

``` bash
git fetch
```

**Example**

``` bash
git fetch origin
```

## 21. git diff

Show file differences.

**Usage**

``` bash
git diff
```

**Example**

``` bash
git diff
```

## 22. git diff --staged

Show staged differences.

**Usage**

``` bash
git diff --staged
```

**Example**

``` bash
git diff --staged
```

## 23. git stash

Temporarily save changes.

**Usage**

``` bash
git stash
```

**Example**

``` bash
git stash
```

## 24. git stash list

List stashes.

**Usage**

``` bash
git stash list
```

**Example**

``` bash
git stash list
```

## 25. git stash pop

Apply stashed changes.

**Usage**

``` bash
git stash pop
```

**Example**

``` bash
git stash pop
```

## 26. git reset --soft

Undo commit but keep changes.

**Usage**

``` bash
git reset --soft HEAD~1
```

**Example**

``` bash
git reset --soft HEAD~1
```

## 27. git reset --hard

Remove commits and changes.

**Usage**

``` bash
git reset --hard HEAD~1
```

**Example**

``` bash
git reset --hard HEAD~1
```

## 28. git revert

Undo a commit safely.

**Usage**

``` bash
git revert <commit-id>
```

**Example**

``` bash
git revert a1b2c3
```

## 29. git rm

Remove file from repo.

**Usage**

``` bash
git rm file.txt
```

**Example**

``` bash
git rm config.yml
```

## 30. git mv

Rename file.

**Usage**

``` bash
git mv old new
```

**Example**

``` bash
git mv app.py main.py
```

## 31. git tag

Create a tag.

**Usage**

``` bash
git tag v1.0
```

**Example**

``` bash
git tag v2.0
```

## 32. git show

Show commit details.

**Usage**

``` bash
git show <commit-id>
```

**Example**

``` bash
git show a1b2c3
```

## 33. git blame

Show who changed each line.

**Usage**

``` bash
git blame file
```

**Example**

``` bash
git blame app.py
```

## 34. git clean -f

Remove untracked files.

**Usage**

``` bash
git clean -f
```

**Example**

``` bash
git clean -f
```

## 35. git archive

Create archive from repo.

**Usage**

``` bash
git archive
```

**Example**

``` bash
git archive --format zip HEAD > project.zip
```

## 36. git shortlog

Summarize commits.

**Usage**

``` bash
git shortlog
```

**Example**

``` bash
git shortlog
```

## 37. git describe

Show latest tag.

**Usage**

``` bash
git describe
```

**Example**

``` bash
git describe --tags
```

## 38. git config

Configure Git user.

**Usage**

``` bash
git config --global user.name "name"
```

**Example**

``` bash
git config --global user.email "email@example.com"
```

## 39. git reflog

Show reference history.

**Usage**

``` bash
git reflog
```

**Example**

``` bash
git reflog
```

## 40. git cherry-pick

Apply commit from another branch.

**Usage**

``` bash
git cherry-pick <commit>
```

**Example**

``` bash
git cherry-pick a1b2c3
```

## 41. git pull --rebase

Pull with rebase.

**Usage**

``` bash
git pull --rebase
```

**Example**

``` bash
git pull --rebase origin main
```

## 42. git push --force

Force push commits.

**Usage**

``` bash
git push --force
```

**Example**

``` bash
git push --force origin main
```

## 43. git branch -d

Delete branch.

**Usage**

``` bash
git branch -d <branch>
```

**Example**

``` bash
git branch -d dev
```

## 44. git branch -D

Force delete branch.

**Usage**

``` bash
git branch -D dev
```

**Example**

``` bash
git branch -D feature
```

## 45. git push origin `<branch>`{=html}

Push specific branch.

**Usage**

``` bash
git push origin dev
```

**Example**

``` bash
git push origin feature-api
```

## 46. git pull origin `<branch>`{=html}

Pull specific branch.

**Usage**

``` bash
git pull origin dev
```

**Example**

``` bash
git pull origin feature-login
```

## 47. git remote remove

Remove remote repo.

**Usage**

``` bash
git remote remove origin
```

**Example**

``` bash
git remote remove origin
```

## 48. git remote rename

Rename remote.

**Usage**

``` bash
git remote rename origin upstream
```

**Example**

``` bash
git remote rename origin upstream
```

## 49. git show-branch

Show branch history.

**Usage**

``` bash
git show-branch
```

**Example**

``` bash
git show-branch
```

## 50. git bisect

Find buggy commit.

**Usage**

``` bash
git bisect start
```

**Example**

``` bash
git bisect start
```

## 51. git help

Show Git help.

**Usage**

``` bash
git help
```

**Example**

``` bash
git help commit
```

## 52. git restore

Restore file changes.

**Usage**

``` bash
git restore file
```

**Example**

``` bash
git restore app.py
```

## 53. git restore --staged

Unstage file.

**Usage**

``` bash
git restore --staged file
```

**Example**

``` bash
git restore --staged app.py
```

## 54. git worktree

Manage multiple working trees.

**Usage**

``` bash
git worktree add
```

**Example**

``` bash
git worktree add ../project-dev dev
```

## 55. git pull --tags

Pull tags.

**Usage**

``` bash
git pull --tags
```

**Example**

``` bash
git pull --tags origin
```

## 56. git push --tags

Push tags.

**Usage**

``` bash
git push --tags
```

**Example**

``` bash
git push --tags origin
```

## 57. git log --graph

Show history graph.

**Usage**

``` bash
git log --graph
```

**Example**

``` bash
git log --graph --oneline
```

## 58. git merge --abort

Abort merge.

**Usage**

``` bash
git merge --abort
```

**Example**

``` bash
git merge --abort
```

## 59. git rebase --abort

Abort rebase.

**Usage**

``` bash
git rebase --abort
```

**Example**

``` bash
git rebase --abort
```

## 60. git rebase --continue

Continue rebase.

**Usage**

``` bash
git rebase --continue
```

**Example**

``` bash
git rebase --continue
```

