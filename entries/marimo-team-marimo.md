# marimo-team/marimo

## 简介

响应式 Python 笔记本：运行一个单元格或操作界面控件时，会自动运行依赖它的单元格，或将其标记为过期。笔记本保存为纯 Python 文件，可作为脚本执行或部署为应用。

## 适用场景

- 适合：制作可调参数的课堂演示，例如电路参数变化、光伏或负荷数据实验，并把实验代码纳入 Git 管理。
- 不适合：需要保留按任意顺序执行单元格的工作方式，或已有大量依赖 Jupyter 专有格式、暂时不打算迁移的课程资料。

## 快速用法

对照上游 [README](https://github.com/marimo-team/marimo#readme)（2026-12-30，main；未在本机实测）：

```bash
pip install marimo
marimo tutorial intro
```

编辑和运行自己的笔记本：

```bash
marimo edit
marimo run your_notebook.py
```

## 推荐理由

滑块等控件可以直接绑定 Python 代码，笔记本又是普通 ` .py ` 文件，方便把同一份实验同时用于课堂演示、脚本运行和版本管理。

持续好评：仓库创建于 2023-08-15，近期仍持续维护。默认分支最近一次提交：2026-12-30 01:01（Asia/Shanghai），[cfbc6ab](https://github.com/marimo-team/marimo/commit/cfbc6abe64d9ca8aa22d8b8b82998dd18e8b7e36)。

## 入库日期

2026-12-30

## 许可证

Apache-2.0（2026-12-30 核对上游许可证文件）。

## 星数

24,098 Star（查询日期：2026-12-30，GitHub API）。

## 源链接

https://github.com/marimo-team/marimo

## 是否已 Star

是（2026-12-30，PUT user/starred 返回 204，复查 GET 返回 204）。
