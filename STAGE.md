# Subtask 4：这一阶段做完，项目长这样

本目录是“实现完 Subtask 4”之后的完整项目快照。代码从最终实现里**只保留这一阶段需要的函数**；后面阶段的命令仍然能被调用，但都是空实现（什么都不打印，也不改仓库）。

> 数据格式从 Subtask 1 起就是同一套，所以上一阶段创建的 `.gitlite` 可以直接拿给下一阶段的程序用。

## 这一阶段已经实现

- `checkout` 三种形式
- `reset`
- `checkUntracked()` / `replaceWorktree()` / `writeWorkFile()`

## 还没实现（空函数）

`merge` 和 Bonus 的全部命令

## 和上一阶段的区别

只加 `checkout` / `reset`；复用上一阶段的 `branchId` 和这一阶段新写的两个工具函数。

## 编译

```bash
cmake -S . -B build && cmake --build build
```

（Windows 下请在 WSL 里跑；也可以直接用 g++。产物是 `build/gitlite`。）

## 测试

```bash
cd testing
python3 tester.py samples/4-*.in
```

> 说明：更后面的测试现在失败是正常的。个别 ignore 测试会在 Windows 上因为文件名带 `*` 而无法运行（Linux/WSL 正常）。

## 建议先读哪里

- `include/Gitlite.h`：三个抽屉（blob / commit / state）的定义；
- `src/Storage.cpp`：持久化和 revision 解析；
- `src/Commands.cpp`：这一阶段新加的命令；
- `src/SomeObj.cpp`：哪些命令是空实现，注释写了它们属于哪个 Subtask。
