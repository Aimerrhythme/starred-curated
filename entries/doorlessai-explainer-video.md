# doorlessai/explainer-video

## 简介

面向 Claude Code、Codex、Cursor 与 Google Antigravity 的讲解视频制作 Skill，内置 132 套确定性 Three.js / WebGL / Canvas 动画模板（含 100+ 仿 3Blue1Brown、Kurzgesagt、Vox、Fern 等 YouTube 频道风格及 32 套产品演示模板），零 AI 视频 API 费用本地渲染 1080p MP4。

## 适用场景

- 适合：制作课程原理科普动画、算法/电力概念可视化短视频、开源项目演示片，要求文字与数据准确、修改台词可复现重渲染且不想付高昂视频模型费用。
- 不适合：需要真实人物实拍或电影级写实镜头生成的场景。

## 快速用法

对照上游 README「Quick Start」（2026-12-23，main；未在本机实测）：

- 通过 skills.sh 一行安装：

```bash
npx skills add doorlessai/explainer-video
```

- 或完整克隆后安装依赖：`git clone https://github.com/doorlessai/explainer-video.git && cd explainer-video && npm install`。
- 安装后在 Claude Code / Codex / Cursor 中用自然语言指定风格与时长，让 Agent 选取模板并导出 1080p MP4。具体内置风格名录与音频/字幕管线细节未逐项实测（未核实）。

## 推荐理由

绕开文生视频模型文字乱码、数据幻觉与按次抽卡计费的问题，把高质量科普频道的动效骨架沉淀成可由编程 Agent 驱动的代码模板，对备课和教学短视频制作很实用。2026 年 12 月初发布，入库时约 5,516 Star，近期 Star 激增；MIT。

## 入库日期

2026-12-23

## 源链接

https://github.com/doorlessai/explainer-video

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
