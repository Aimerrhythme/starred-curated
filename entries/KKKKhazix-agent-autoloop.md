# KKKKhazix/agent-autoloop

## 简介

中文开源的命令行 Agent 自动化中台：把定时任务、GitHub Issue、告警等事件按 `rules.json` 派给本机已登录的 Claude Code、Codex 等 CLI Agent，干完一轮就退出；遇到删数据、花钱、对外发消息这类拿不准的事，推卡片到飞书 / 钉钉 / 企微 / Slack / 桌面通知等你拍板，回答后接上原会话继续。

## 适用场景

- 适合：想让本机的 CLI Agent 在后台定时写早报、巡检网站、跟进 Issue、整理收件箱，并且关键动作保留人工确认；研究「事件 → 规则 → Agent → 人在回路」的最小架构。
- 不适合：需要多人协作的云端调度平台或 Web 控制台（它刻意没有后台界面）；手上还没有一个能用的命令行 Agent。

## 快速用法

对照上游 README「上手」（2026-11-18 版本）。需要 Node 24+、Git 和一个已登录的命令行 Agent。安装脚本是 `curl | sh` 形式，建议先打开脚本读一遍：

```bash
curl -fsSL https://raw.githubusercontent.com/KKKKhazix/agent-autoloop/main/install.sh | sh
agent-autoloop try      # 跑一遍「提问 → 等回复 → 拍板 → 接着干完」
agent-autoloop status
```

规则写在 `~/.agent-autoloop/rules.json`，README 里有早报、Issue 跟进、收件箱分诊等现成模板。

## 推荐理由

内核零外部依赖、事件源 / Agent / 通知通道都能插拔，「等回复期间不占进程、不花 Token」的设计讲得很清楚，中文文档也完整，适合当个人自动化的参考实现。2026-11-03 新开源，入库时约 5,800 Star，MIT，属于近期 Star 激增的一类。

## 入库日期

2026-11-18

## 源链接

https://github.com/KKKKhazix/agent-autoloop

## 是否已 Star

是（2026-11-18，每周策展自动化代为点亮）。
