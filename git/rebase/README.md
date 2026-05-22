[TOC]
##  README
### 说明

`rebase`复制`commit`：以别的分支的`commit`为基础，将当前分支的`commit`复制到别的分支，并将当前分支指向最新的复制`commit`。

`rebase`的理解：不管如何，以别的分支最新`commit`为基础，重新提交当前分支的`commit`，让当前分支保持有最新数据。

`rebase`的理解的例子：本来分支是并行的，也就是他们都同时在打`commit`。当前分支B对分支A做`rebase`后，相当于将分支B的`commit`全搬到分支A最新`commit`后面，最后得到的分支B是：先完成分支A的`commit`，再完成分支B的`commit`。也就是串行的执行结果。

`rebase`复制`commit`的方式：只是差异化数据内容的复制，不是复制`commit`号。也就是复制后会得到新的`commit`。


### 用法

非交互式：
```shell
git rebase <其他分支名>
```

交互式决定`commit`的去留和排序：
```shell
git rebase -i <其他分支名>
```
