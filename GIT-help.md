### Git while working

#### Editor to VIM

```
export GIT_EDITOR=vim
```

#### branch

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
or
```
git branch -m <oldname> <newname>
```

remove already deleted branches in remote
```
git remote prune origin
```

change tracking upstream

```
git push -u origin branch_name
```

```
git branch branch_name --set-upstream-to your_new_remote/branch_name
```
or
```
git branch branch_name -u your_new_remote/branch_name
```



#### editing pull request

1. do some edits
2. add changes and push
```
git add .
git commit --amend --no-edit
git push --force
```

#### remote

rename remote branch
```
git branch -m newname
git push origin :oldname # delete old
git push origin newname  # push new
```

set remote url
```
git remote set-url origin https://github.com/seanshpark/coreclr.git
```

add remote
```
git remote add upstream http://github.com/dotnet/coreclr.git
git remote add upstream http://github.com/dotnet/corefx.git
```

#### undo

undo last commit 
```
git reset --soft HEAD~1 
git reset (file)
```

undo add file
```
git reset <filename>
```

check all untracked files
```
git clean -ndx .
```

remove all untracked files
```
git clean -dfx .
```

#### patch

get the patch
```
# git checkout to applied version
git format-patch (hash of previous version)
```
it'll drop a patch file with two diffs


apply the patch
```
# see status
git apply --stat (the patch file)
# check
git apply --check (the patch file)
# apply
git am < (the patch file)
```
#### Detect TAB

```
git grep -P '\t'
```

#### Remove old remote branch information in local

If your local has delete remote branch and want to remove them,
```
git fetch origin --prune
```

#### Set name, email for repo

```
git config --local user.email "user@domain.com"
git config --local user.name "Firstname Lastname"
```

### Submodule

Submodule update inside the submodule
```
git pull origin master
```

Update to parent master
```
git add [submodule]
git commit -m "bla bla bla"
git push
```

Update submodules
```
git submodule update --init --recursive
```

### Better log

```
git config --global alias.lg "log --all --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

and then
```
git lg
```

from : https://coderwall.com/p/euwpig/a-better-git-log

### Cache id and password

```
$ git config credential.helper 'cache --timeout=2592000'
$ git push http://example.com/repo.git
Username: <type your username>
Password: <type your password>

[work for 30 days]
$ git push http://example.com/repo.git
[your credentials are used automatically]
```

from : https://git-scm.com/docs/git-credential-cache

### User .gitignore

To set User level `.gitignore`,

Edit `~/.gitignore_global` and add files to ignore to all git projects in User level.

And run
```
git config --global core.excludesfile ~/.gitignore_global
```


### Amend multiple commits

- https://wideopentech.com/how-do-i-amend-multiple-commits-with-git/
