[TOC]
##  README
### 说明

`pull`：相当于`git fetch && git merge <远程分支名> && git merge ...`，也就是先下载数据和更新远程分支引用，再`merge`和更新本地分支引用


### 使用

`git fetch && git merge ...`：
```shell
git pull
```

`git fetch && git rebase ...`：
```shell
git pull --rebase
```

完整用法：
```shell
git pull <远程仓库名> <本地分支名>

git pull <远程仓库名> <远程分支名/commitID/...>:<本地分支名>
```
