[TOC]
##  README
### 说明

`revert`：当`reset`后，代码只有在本地生效，对于远程分支若要同步，则需要执行`revert`打出一个新的`commit`再推送`commit`。


### 用法

仅仅是分支引用改变，不动当前代码：
```shell
git revert HEAD

git revert <分支名>
```
