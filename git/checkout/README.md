[TOC]
##  README

`commit`的引用：分支名引用、`HEAD`引用

`HEAD`：指向当前工作的分支和`commit`

`checkout`：切换当前工作的分支，或让`HEAD`指向目标分支的最新`commit`同时切换分支

`HEAD`：触发指向的情景：1.`git checkout <commit ID>`。2.`git commit`或`git commit -m ""`


### 切换分支用法

切换分支：
```shell
git checkout <分支名>
```

切换分支（若不存在则先创建）：
```shell
git checkout -b <分支名>
```

### 切换`commit`用法

让`HEAD`指向`commit`并切换分支（注意，这里没有动分支引用）：
```shell
git checkout <commit ID>
```

快捷用法1：
```shell
git checkout <分支名>^               # 一个^表示找一次父commit
git checkout HEAD^                   # 一个^表示找一次父commit
git checkout HEAD^<第几个父commit>   # 对于多父commit的场景使用
```

快捷用法2：
```shell
git checkout <分支名>~<移动次数>   # 表示找多少次父commit
git checkout HEAD~<移动次数>       # 表示找多少次父commit
```

快捷用法3：`^`和`~`串连起来使用


### 跟踪远程分支方式切换并创建用法

```shell
git checkout -b <本地分支名> <远程分支名>
```
