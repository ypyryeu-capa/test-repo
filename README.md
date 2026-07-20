1. List all the remote tracking branches
```sh 
git ls-remote
``` 

2. Add `git c "commit message"` alias for adding everything and creating a commit.
```sh
git config --global alias.c '!git add -A && git commit -m'
```
