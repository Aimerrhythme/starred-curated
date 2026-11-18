# PapilotAI/papilot

## 简介

开源 AI LaTeX 编辑器：直接在编译好的 PDF 上框选句子、公式或图，写一句批注，由你已有的 Agent（Codex、Claude、Cursor、DeepSeek、Qwen 等）去改 `.tex` 源码，结果以排版后的前后对比呈现，逐条接受 / 拒绝。文件留在本地，每次修改进 Git 历史。

## 适用场景

- 适合：写论文、教材讲义、学位论文、Beamer 课件时，想让 AI 帮忙改写但又要逐条审核；和合作者通过 Git 同步 LaTeX 项目。
- 不适合：不用 LaTeX 的文档（Word / Markdown）；没有本地 TeX 发行版、只想在线编辑的场景（Overleaf 更省事）。

## 快速用法

对照上游 README「Quick start」（2026-11-18 版本）。需要 Git 和 TeX Live / MacTeX；可下载桌面版，或用 npm 版（Node.js 22.22+，会打开浏览器界面）：

```bash
npm install -g papilot
papilot demo        # 先用示例项目试一遍
```

正式使用时选择包含 `.tex` 的文件夹，选一个已登录的 Agent，在 PDF 上标注即可。

## 推荐理由

把「审 LaTeX diff」换成「审排版后的 PDF diff」，解决了用 AI 改 LaTeX 时最费脑的一步；不绑定特定模型、文件不上云。对写论文和出课件讲义都直接有用。2026-10-26 新开源，入库时约 360 Star，MIT，属于近期新项目。

## 入库日期

2026-11-18

## 源链接

https://github.com/PapilotAI/papilot

## 是否已 Star

是（2026-11-18，每周策展自动化代为点亮）。
