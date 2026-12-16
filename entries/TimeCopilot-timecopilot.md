# TimeCopilot/timecopilot

## 简介

开源「预测 Agent」：用大模型做调度和解释，底下统一接入 30 多个时间序列基础模型（Amazon Chronos、Salesforce Moirai、Google TimesFM、Nixtla TimeGPT 等）以及统计模型，能用自然语言提问完成预测、交叉验证、模型对比和异常检测，并用文字说明为什么选这个模型。

## 适用场景

- 适合：负荷 / 光伏 / 风电出力预测类毕设里快速建立「时间序列基础模型」基线，再和自己的 LSTM、随机森林对比；课堂演示「LLM + 专业模型」的 Agent 分工；只有一列时间序列、想先看看各模型大致表现。
- 不适合：没有可用 LLM API Key 的离线环境（默认调用 `openai:gpt-4o-mini`）；要求结果完全可复现、可审计的正式预测（LLM 选模型的过程有随机性）；Intel 芯片 macOS（README 注明暂不支持）。

## 快速用法

对照上游 README「Quickstart in 30 sec」「Hello World Example」（2026-12-16，main，PyPI v0.0.43）：

```bash
export OPENAI_API_KEY=...        # 默认 LLM 为 openai:gpt-4o-mini，可用 --llm 换
uvx timecopilot forecast https://otexts.com/fpppy/data/AirPassengers.csv \
  --query "How many air passengers are expected in total in the next 12 months?"
```

Python 中 `pip install timecopilot` 后 `from timecopilot import TimeCopilot`，输入 DataFrame 至少要有 `unique_id`、`ds`（时间）、`y`（数值）三列——这一点和 Nixtla 系列库一致，换成自己的负荷数据时按此整理列名即可。需要 Python 3.10+。未实际运行（需 API Key，未核实）。

## 推荐理由

时间序列基础模型各家接口不一，单独试一遍成本高；TimeCopilot 把它们收进同一套 `unique_id / ds / y` 数据格式，再让 LLM 负责特征分析、选型和解释，正好对应「电力负荷预测 + 机器学习」类选题想要的基线对比。README 称在 GIFT-Eval 基准排名第一、相关工作被 NeurIPS 2025 BERTs Workshop 接收（以上为项目自述）。2025-06 创建，入库时约 640 Star，持续发版（12 月初 v0.0.43），属于持续好评；MIT。上周备选，本周核实后入库。

## 入库日期

2026-12-16

## 源链接

https://github.com/TimeCopilot/timecopilot

## 是否已 Star

是（2026-12-16，每周策展自动化代为点亮）。
