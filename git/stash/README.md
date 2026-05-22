[TOC]
##  README
### 说明

将已经追踪的文件的修改的内容保存到栈。

### 使用

查看保存的栈列表：
```shell
git stash list
```

仅保存已追踪的修改内容：
```shell
git stash [save "备注信息"]
```

保存已经追踪的修改内容和未追踪的文件：
```shell
git stash -u
```

恢复最新的一次保存（不从栈中删除）：
```shell
git stash apply
```

恢复最新的一次保存（从栈中删除）：
```shell
git stash pop
```

删除指定stash
```shell
git stash drop stash@{0}
```

清空所有暂存
```shell
git stash clear
```


