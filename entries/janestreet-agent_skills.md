# janestreet/agent_skills

## 简介

Jane Street 从内部导出的 Agent Skill 合集，目前只有一个 `socratic-tutor`：让大模型按苏格拉底式提问当私人导师——先做诊断，再画 0–5 级技能地图，一次只问一个问题，带间隔复习和最终测评。

## 适用场景

- 适合：自学一门新课（例如信号与系统、电机学）时让 Agent 逼自己回答而不是直接给答案；备课时参考它的提问节奏，设计课堂追问或课后自测。
- 不适合：想要一个技能大全或可投稿的社区仓库（上游明确不收新 skill、不改原文的 PR）；需要直接给出完整讲解或代码的场景。

## 快速用法

对照上游 README「How to use」（2026-11-25 版本）：

- 支持 `SKILL.md` 格式的编程 Agent：把 `socratic-tutor/` 目录拷进 Agent 的 skills 文件夹，然后说「teach me X」。
- 普通聊天机器人：把 `socratic-tutor/SKILL.md` 的正文贴进对话或自定义系统提示，后面接上想学的内容。

## 推荐理由

内容很少但是真实在用的内部提示，结构（诊断 → 技能地图 → 单问推进 → 复习 → 测评）可以直接迁移到教学设计。2026-11-03 公开，入库时约 11,670 Star，MIT，最近提交 2026-11-18（Asia/Taipei），属于近期 Star 激增的一类。

## 入库日期

2026-11-25

## 源链接

https://github.com/janestreet/agent_skills

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
