# sybil-solutions/inference-optimisation-skill

## 简介

一份给编程 Agent 用的 Skill：让 Agent 按「先算理论上限 → 一次只改一处 → 与前后对照组交替测量 → 长上下文稳定性门槛 → 固定版本再发布」的流程，爬坡优化本地大模型推理服务的速度（单/多用户解码、投机解码、prefill、KV cache、启动时间与首 token 延迟）。附带纯标准库 Python + bash 的测速脚本。

## 适用场景

- 适合：自己在实验室显卡或笔记本上用 vLLM、SGLang、llama.cpp、ExLlama 部署本地模型，想知道「这块卡理论上最多多少 tok/s」、哪些参数真有用；带学生做「本地大模型部署」类毕设时，用它的测量方法（中位数、交替对照、真实 token 计数）规范实验数据。
- 不适合：只用云端 API、不自己部署模型；想要一键加速工具（它是方法论 + 测量脚本，不是推理引擎）。

## 快速用法

对照上游 README「Install」「Quick start without an agent」（2026-12-09，main）。装进 Claude Code：

```bash
git clone https://github.com/sybil-solutions/inference-optimisation-skill
mkdir -p ~/.claude/skills
cp -r inference-optimisation-skill/skills/inference-optimisation ~/.claude/skills/
```

不用 Agent、只算理论上限（示例 JSON 已核对存在于 `skills/inference-optimisation/examples/`）：

```bash
S=skills/inference-optimisation
python3 $S/scripts/ceiling.py $S/examples/ceiling-ornith-b390.json
```

对已有 OpenAI 兼容服务测速：复制 `examples/config-existing-server.json` 改 `base_url`/`model` 后 `python3 $S/scripts/bench.py run configs/base.json`（未核实，未实际运行）。其他 Agent 可直接读 `SKILL.md` 或粘贴 `PROMPT.md`。

## 推荐理由

多数「推理加速」资料是一张参数清单，这个 Skill 把测量纪律写死：先用「每 token 字节数 ÷ 带宽」算解码上限，噪声按 ±5–10% 估计、必须同时赢过前后两个对照组才算有效，失败也要记进 ledger。README 给了 Intel Arc、RTX 3090、H200 上的前后对比并链接原始数据。和已收录的 `shanselman/gputaskman`（看显存构成）、`opensetlabs/openset-llm`（CPU 推理）互补。2026-11-16 创建，入库时约 3,300 Star，属于近期 Star 激增；MIT。默认分支只有一次提交（内容一次性导出），后续是否持续维护待观察。上周备选，本周核实后入库。

## 入库日期

2026-12-09

## 源链接

https://github.com/sybil-solutions/inference-optimisation-skill

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
