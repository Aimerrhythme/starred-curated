# TIGER-AI-Lab/WebsiteBench

## 简介

滑铁卢大学 TIGER Lab 的 Agent 评测基准：让 Agent 通过浏览器探索一个真实生产级网站，再逆向重建出外观和行为尽量一致的全栈版本。70 个网站、46,916 个隐藏测试用例，按功能检查加视觉 SSIM ≥ 0.99 判定通过。

## 适用场景

- 适合：比较不同编程 Agent / 模型在「看网页 → 还原前后端」这类长链路任务上的真实能力；想了解 Agent 基准怎么设计隐藏用例、视觉比对和防训练污染（canary GUID）。
- 不适合：只想要一个网页克隆工具（它是评测，不是生产工具）；没有 Docker 或不打算花模型 API 费用的场合；参考网站内容仅限非商业研究使用。

## 快速用法

对照上游 README「Tasks」「Running the benchmark」（2026-12-02 版本）：

```bash
pip install websitebench
websitebench download --task medium          # 只下载任务看结构

uv tool install harbor==0.25.0               # 需要 Docker
harbor run --task websitebench/medium@v1 --agent oracle   # 用参考解检查单个任务
```

正式跑全部 70 个任务需设置模型 API Key 并把 `--task` 换成 `--dataset websitebench/WebsiteBench@v1`，完整的放行主机参数见 README；每次试验得分在 `jobs/<job>/<trial>/verifier/reward.txt`。

## 推荐理由

现有网页类基准多测「能不能点对按钮」，它测的是端到端复刻一个可用网站，并公开排行榜（https://website-bench.com/），能直观看到当前 Agent 在大工程上的差距。2026-11-04 创建，入库时约 890 Star，近期新项目；代码与任务定义 Apache-2.0。上周备选，本周核实后入库；入库时还没有正式 release。

## 入库日期

2026-12-02

## 源链接

https://github.com/TIGER-AI-Lab/WebsiteBench

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
