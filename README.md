# c-study

C 语言学习与练习代码仓库。

## 目录结构

```text
c-study/
├── README.md
├── LICENSE
├── .gitignore
├── resources/     # 通用学习资源整理：高星项目清单与学习路线
│   ├── README.md
│   ├── c-learning-projects.md
│   └── learning-roadmap.md
├── exam/          # 专升本 C 语言备考资料
│   ├── README.md
│   ├── syllabus.md
│   ├── exam-projects.md
│   ├── exam-points.md
│   └── study-plan.md
├── basics/        # 基础语法：变量、运算符、分支、循环
├── functions/     # 函数、数组与字符串
├── pointers/      # 指针与内存管理
├── structs/       # 结构体、枚举、单链表
├── algorithms/    # 排序、查找等基础算法
└── notes/         # 错题与知识点笔记
```

> 代码目录会随学习进度逐步添加；当前仓库包含初始文件、`resources/` 学习资源整理与 `exam/` 专升本备考资料。

## 学习资源

- [C 语言高星学习项目清单](resources/c-learning-projects.md)：按类别整理的 GitHub 高 Star C 语言学习项目（入门教程、数据结构与算法、学习路线、实战项目、书单）。
- [C 语言学习路线](resources/learning-roadmap.md)：从基础语法到指针、数据结构与进阶方向的阶段规划，对应本仓库目录。

## 专升本备考

- [专升本 C 语言备考资料](exam/README.md)：湖北专升本 C 语言考纲与教材对比、专项 GitHub 项目清单、知识点自检表和复习路线。
- [湖北师范大学 / 黄冈师范学院考纲对比](exam/syllabus.md)
- [专升本 C 语言相关 GitHub 项目清单](exam/exam-projects.md)
- [C 语言知识点自检清单](exam/exam-points.md)
- [专升本复习路线](exam/study-plan.md)

## 编译与运行

```bash
gcc main.c -o main -std=c99 -Wall -Wextra
./main
```

Windows 下可使用 Dev-C++，按 C99 标准编译。

## 许可证

[MIT](LICENSE)
