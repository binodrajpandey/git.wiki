### Method 1
1. On branch `a`, commit and push. Now, if you want to revert your latest commit on branch `a`.
```console 
 git log
 git revert <commit hash>
 git push origin a
```

This method will increase the number of commits. 

### Method 2 multiple commits
git revert --abort