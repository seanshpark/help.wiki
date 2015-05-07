#### Git while working

delete branch local
```
git branch -d <branchName>
```

delete remote branch at server
```
git push origin --delete <branchName>
```

rename branch
```
git branch -m <newname>
```

rename remote branch
```
git branch -m newname
git push origin :oldname # delete old
git push origin newname  # push new
```

undo last commit 
```
git reset --soft HEAD~1 
git reset (file)
```

undo last commit
```
git reset --soft HEAD~1
```

undo add file
```
git reset <filename>
```
