# Git Cheatsheet

### View commit history
```bash
git log --oneline --graph --all
```
### Move commits or files (cherry-pick / checkout)
```bash
git cherry-pick <commit-hash>
git checkout <branch-name> -- <file-path>
```
### View tags history
```bash
git show <tag-name>
```
### Delete branch
```bash
git branch -d <branch-name>
```
### List all branches
```bash
git branch -a
```
