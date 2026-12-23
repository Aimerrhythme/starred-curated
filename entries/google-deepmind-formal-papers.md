# google-deepmind/formal-papers

## 简介

Google DeepMind 开源的 Lean 4 机器验证数学与计算机科学论文形式化集合，配套共享基础库 `PaperLib`（构建于 Mathlib 与 TauCeti 之上），并用 `@[megatheorem]` 显式追踪尚未补全前置证明的公理依赖。

## 适用场景

- 适合：研究 AI 辅助定理证明、Lean 4 形式化工程实践，或需要查阅某篇数学/CS 论文机器验证版本与公理审计清单的人。
- 不适合：只做常规数值计算或应用型工程开发、不需要形式化证明验证的任务。

## 快速用法

对照上游 README「Quickstart」（2026-12-23，main；未在本机实测）：

- 先安装 `elan`（Lean 版本管理器）：`curl https://elan.lean-lang.org/elan-init.sh -sSf | sh`
- 无需克隆整个汇总仓，可按年份子仓稀疏检出单篇论文（以 `formal-papers-2024` 中的 `arxiv/2407.14091` 为例）：

```bash
git clone --filter=blob:none --sparse https://github.com/google-deepmind/formal-papers-2024
cd formal-papers-2024
git sparse-checkout set arxiv/2407.14091
cd arxiv/2407.14091
lake exe cache get
lake build
```

- 可选运行 `lake exe axioms --root Papers` 审计公理依赖（未核实）。

## 推荐理由

上周备选。相比零散的个人 Lean 仓库，它给出了规模化 AI 形式化论文的工程规范——用 `formalization.yaml` 和 `megatheorem` 机制把「已完全证明」与「暂用公理占位」透明区分，且启用了 `warn.sorry = true` 与 `warningAsError = true`。2026 年 12 月初发布，入库时约 1,692 Star，近期持续更新；Apache-2.0。

## 入库日期

2026-12-23

## 源链接

https://github.com/google-deepmind/formal-papers

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
