# c-study

C 语言学习与练习代码仓库。

## 目录结构

```text
c-study/
├── README.md
├── LICENSE
├── .gitignore
├── resources/     # 学习资源整理：高星项目清单与学习路线
│   ├── README.md
│   ├── c-learning-projects.md
│   └── learning-roadmap.md
├── basics/        # 基础语法：变量、运算符、分支、循环
├── functions/     # 函数、数组与字符串
├── pointers/      # 指针与内存管理
├── structs/       # 结构体、枚举、单链表
├── algorithms/    # 排序、查找等基础算法
└── notes/         # 错题与知识点笔记
```

> 代码目录会随学习进度逐步添加；当前仓库包含初始文件与 `resources/` 学习资源整理。

## 学习资源

- [C 语言高星学习项目清单](resources/c-learning-projects.md)：按类别整理的 GitHub 高 Star C 语言学习项目（入门教程、数据结构与算法、学习路线、实战项目、书单）。
- [C 语言学习路线](resources/learning-roadmap.md)：从基础语法到指针、数据结构与进阶方向的阶段规划，对应本仓库目录。

## 编译与运行

```bash
gcc main.c -o main -std=c99 -Wall -Wextra
./main
```

Windows 下可使用 Dev-C++，按 C99 标准编译。

## 许可证

[MIT](LICENSE)
