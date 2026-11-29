# Subtask 4 设计说明

## 恢复文件、切换分支和回退各自改什么

本版把三种 `checkout` 和 `reset` 接入仓库。[SomeObj.cpp](src/SomeObj.cpp) 将用户的写法对应到 [Commands.cpp](src/Commands.cpp) 中的操作。文件正文始终从目标提交快照给出的 blob ID 取得。

| 调用 | 工作目录 | 引用与暂存区 |
| --- | --- | --- |
| `checkout -- f` | 从当前头恢复 `f`。 | 引用与暂存区保持原值。 |
| `checkout rev -- f` | 解析 `rev`，从该提交恢复 `f`。若快照里没有该文件，写入前报错。 | 引用与暂存区保持原值。 |
| `checkout dev` | 恢复目标分支的整份快照。 | 把当前分支名改为 `dev`，清空暂存区。 |
| `reset rev` | 恢复指定提交的整份快照。 | 当前分支名保持原值，将它指向 `rev`，清空暂存区。 |

## 疑似覆盖用户文件时怎样处理

对整份快照操作时，先由 `checkUntracked` 检查目标将写入的路径。若同名工作文件已存在、当前头没有跟踪、文件没有暂存添加、也没有被忽略，就在改动任何文件前报错。通过检查后，`replaceWorktree` 先写目标快照中的文件，再删去原快照有而目标快照没有的文件，其余工作文件原样保留。[工作区读写](src/Storage.cpp)

分支名、分支头与暂存区保存在 `.gitlite/state`。整份恢复成功后才更新并保存状态。单文件恢复只写那个工作文件。例如，当前提交保存 A，暂存了 B，后来执行 `checkout -- f`。工作文件回到 A，暂存仍指向 B，此时执行 `commit` 仍可提交 B。

编译后，在 `testing/` 下运行 `python3 tester.py samples/4-*.in`。
