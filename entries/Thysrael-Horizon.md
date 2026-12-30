# Thysrael/Horizon

## 简介

自托管的 AI 新闻雷达，从多个信息源收集内容，经过筛选、去重后生成中英文简报。不同类型的内容可以使用各自的评分标准和输出结构。

## 适用场景

- 适合：跟踪 AI 行业动态，或为自己感兴趣的主题（如嵌入式、LLM 推理）配置每日阅读摘要。
- 不适合：不想配置模型服务或维护本地运行环境，只想直接阅读现成新闻的场景。

## 快速用法

对照上游 [README](https://github.com/Thysrael/Horizon#readme)（2026-12-30，main；未在本机实测）：

需要 Python 3.11.5+，推荐使用 `uv`：

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
uv run horizon-wizard
uv run horizon
```

交互向导会询问兴趣并生成 `data/config.json`。手动配置时需自行准备模型 API 凭据；符合条件的 ChatGPT 订阅者可通过登录 ChatGPT 使用。简报保存在 `data/summaries/`，默认抓取最近 24 小时的内容。

## 推荐理由

可以把订阅源、筛选标准和输出格式放在自己控制的配置里，适合把分散的 AI 与工程资讯整理成备课或选题素材。

近期 Star 激增：2026-12-23 至 2026-12-30（UTC 日期，12-30 为查询时的部分数据）新增 7,981 Star。默认分支最近一次提交：2026-12-28 23:09（Asia/Shanghai），[746636a](https://github.com/Thysrael/Horizon/commit/746636a825e737408178eb0a34d0ce55a13e160c)。

## 入库日期

2026-12-30

## 许可证

MIT（2026-12-30 核对上游许可证文件）。

## 星数

24,123 Star（查询日期：2026-12-30，GitHub API）。

## 源链接

https://github.com/Thysrael/Horizon

## 是否已 Star

是（2026-12-30，PUT user/starred 返回 204，复查 GET 返回 204）。
