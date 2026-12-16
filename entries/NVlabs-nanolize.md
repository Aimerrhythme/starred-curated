# NVlabs/nanolize

## 简介

NVIDIA 研究院（NVlabs）开源的编程 Agent 插件：指定一个仓库，让你已经在用的 Claude Code / Codex / Gemini（Antigravity CLI）等 Agent 把它重写成「nano」版本——只保留你勾选的能力，并用冻结的行为检查（原仓库能通过的测试）证明重写后行为一致，目标是减少后续 Agent 读写代码时消耗的 token。

## 适用场景

- 适合：想读懂一个臃肿的开源库（如 `requests`、`click`、`llama.cpp`）的核心逻辑，先看官方已发布的 23 个 nano 版本对照；给学生讲「测试即规格」「重构要有行为回归检查」；评估 Agent 自动重构的可靠性。
- 不适合：没有测试或测试很少的仓库（行为保持无从证明）；直接替换生产依赖；没有可登录编程 Agent 的环境。

## 快速用法

对照上游 README「Quick Start」（2026-12-16，main）：

```bash
uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git
nanolize --version
# 以 Codex 为例接入插件
codex plugin marketplace add https://github.com/NVlabs/nanolize.git
codex plugin add nanolize@nanolize
```

然后在一个干净 Git 检出旁的 Agent 会话里输入 `$nanolize path/to/repo`（Claude Code 为 `/nanolize:nanolize path/to/repo`），本地页面中勾选要保留的能力后提交。所有工作写在 `nanolize-runs/<repository>/` 的独立分支，不动原检出。需要 Python 3.11+；Claude Code / Gemini 运行器另需 `bwrap`。仓库带完整中文手册 `docs/manual.zh-CN.md`。命令照 README 抄录，未实际运行（未核实）。

## 推荐理由

和已收录的 `EL4CTEO/fast-anything`（只把慢函数移植成 Rust 并回放验证）思路相近，但目标从「更快」换成「更小、更好读」，并给出可复核的数字：README 列出 23 个仓库重写后 1,318/1,318 项冻结检查全部通过、源码 token 平均减少约 45%–59%，附技术报告。即使不跑工具，`github.com/nanolize` 下的 nano 版本本身就是读源码的好材料。2026-12-04 创建，入库时约 1,400 Star，属于近期 Star 激增；Apache-2.0。

## 入库日期

2026-12-16

## 源链接

https://github.com/NVlabs/nanolize

## 是否已 Star

是（2026-12-16，每周策展自动化代为点亮）。
