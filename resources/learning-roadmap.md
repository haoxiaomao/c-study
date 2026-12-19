# C 语言学习路线

> 对应本仓库的目录结构，每个阶段学完后把练习代码放进对应目录，错题和要点记在 `notes/`。

| 阶段 | 学习内容 | 仓库目录 | 推荐资源 |
| --- | --- | --- | --- |
| 1 | 变量、数据类型、运算符、分支与循环 | `basics/` | CNote「基础」「入门」；clang-tutorial；Mzzopublic/C 经典示例 |
| 2 | 函数、数组与字符串 | `functions/` | CNote「入门」「进阶」字符串部分；C-CrashCourse |
| 3 | 指针、二级指针、内存管理（malloc/free） | `pointers/` | CNote「进阶」指针与内存部分；C-CrashCourse 指针难点 |
| 4 | 结构体、共用体、枚举、单链表 | `structs/` | CNote「进阶」结构体与链表部分 |
| 5 | 排序、查找、基础数据结构与算法 | `algorithms/` | LeechanX/Data-Structures-and-Algorithms-in-C；TheAlgorithms/C |
| 6 | 进阶方向（按需选择） | 自建目录 | 低层编程路线：lowlevelprogramming-university；嵌入式：embedded-notes、modern-embedded-programming-course；网络编程：mproxy、xfrpc |

## 学习建议

1. 每学一个知识点，在对应目录写一个可编译运行的小程序，用 `gcc xxx.c -o xxx -std=c99 -Wall -Wextra` 检查警告。
2. 每周在 `notes/` 记一次错题和易混点（如指针与数组、`sizeof` 与 `strlen`）。
3. 算法阶段先自己写，再对照 TheAlgorithms/C 的实现。
4. 入门后选一个方向深入，阅读小型开源项目的源码（如 mproxy）。
