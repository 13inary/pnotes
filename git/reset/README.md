[TOC]
##  README
### 说明

`reset`：将**本地git库**的当前分支引用指向某个`commit`


### 用法


改变分支引用和`HEAD`，暂存区的数据恢复到未暂存：
```shell
git reset HEAD [文件名]

git reset <commit ID>

git reset HEAD^              # 一个^表示找一次父commit

git reset HEAD~<移动次数>    # 表示找多少次父commit
```

仅仅改变分支引用和`HEAD`：
```shell
git reset --soft <ID>
```

改变分支引用和`HEAD`，并删除暂存区、删除未暂存的改动：
```shell
git reset --hard <ID>
```
