[TOC]
##  README
### 说明

分支：每一条分支都又多个`commit`串连组成。因为不同分支可以共用`commit`因此分支之间可以交叉。

### 用法

查看本地所有分支：
```shell
git branch
```

查看本地分支+远程仓库分支：
```shell
git branch -a
```

新建分支：
```shell
git branch <分支名>
```

更新追踪的远程分支：
```shell
git branch -u <远程分支名> [本地分支名]   # 若没有本地分支名，则用当前本地分支
```

删除本地分支：
```shell
git branch -d <分支名>
```
