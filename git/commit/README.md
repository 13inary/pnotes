[TOC]
##  README
### 说明

`git`本地库：任何一个分支都是若干个`commit`串连起来。每一个`commit`都是增量差异数据。

差异化数据：将当前的**修改**、**新增**、**删除**和上一个`commit`做比较，得到差异数据。

`commit`：若现在打一个`commit`，会先将`HEAD`指向当前分支引用，再将当前差异数据作为一个`commit`保存到`git`本地库。


### 用法

快速提交用法：
```shell
git commit -m "<提交的描述>"
```

有详细提交描述用法：
```shell
git commit
```
