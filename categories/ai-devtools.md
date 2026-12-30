# AI 与开发工具

模型应用、编程助手、Agent 框架、编辑器和工程化工具。先看它解决哪一类开发问题，再决定要不要往下读条目里的最小用法。

本页只做索引。适用场景、快速用法和推荐理由写在 `entries/` 的单库笔记中。

| 仓库 | 简介 | 入库日期 | 详情 |
| --- | --- | --- | --- |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek 官方插件化 Agent 框架 `dsh`，本地 Web UI 运行（开发者预览） | 2026-10-28 | [笔记](../entries/deepseek-ai-deepseek-harness.md) |
| [lexmount/moli](https://github.com/lexmount/moli) | Rust 写的 Agent 专用无头浏览器，网页转 Markdown / 语义树，兼容 CDP | 2026-10-28 | [笔记](../entries/lexmount-moli.md) |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | 中文开源书《深入理解 AI Infra》，量化推导 LLM 推理与训练系统，附复算脚本 | 2026-10-28 | [笔记](../entries/bojieli-ai-infra-book.md) |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 用代码写幻灯片，方便 AI agent 维护可进 git 的课件 | 2026-10-28 | [笔记](../entries/open-slide-open-slide.md) |
| [wxyhgk/retain-pdf](https://github.com/wxyhgk/retain-pdf) | 保留版面、公式和结构的 PDF 翻译，支持对照阅读和文档问答 | 2026-10-28 | [笔记](../entries/wxyhgk-retain-pdf.md) |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 从历史会话学习、给编程 Agent 降 token 成本的插件（Claude Code、Codex 等） | 2026-11-04 | [笔记](../entries/microsoft-TokenEconomizer.md) |
| [academa-labs/manimgx](https://github.com/academa-labs/manimgx) | 兼容 Manim API 的 Rust 3D 数学动画引擎，适合 Agent 生成教学动画 | 2026-11-04 | [笔记](../entries/academa-labs-manimgx.md) |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | LangChain 开箱即用 Agent 框架：子 Agent、文件系统、记忆、Skills | 2026-11-04 | [笔记](../entries/langchain-ai-deepagents.md) |
| [langchain-ai/design-agent](https://github.com/langchain-ai/design-agent) | LangChain 开源的设计 Agent：按品牌规范出图、幻灯片、图表和短视频，基于 Deep Agents | 2026-11-11 | [笔记](../entries/langchain-ai-design-agent.md) |
| [aa1143/NamiAgent](https://github.com/aa1143/NamiAgent) | 中文零基础 AI Agent 教程，从 100 行循环逐课加到 MCP、子 Agent、记忆，可本地运行 | 2026-11-11 | [笔记](../entries/aa1143-NamiAgent.md) |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | Vercel Labs 的 headless 行为库 UI SDK：焦点、键盘、弹层、ARIA 交给库，组件交给 Agent 写，多框架适配（beta） | 2026-11-18 | [笔记](../entries/vercel-labs-ui.md) |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | 中文命令行 Agent 自动化中台：按规则把定时/外部事件派给 Claude Code、Codex，拿不准时推卡片等人拍板 | 2026-11-18 | [笔记](../entries/KKKKhazix-agent-autoloop.md) |
| [PapilotAI/papilot](https://github.com/PapilotAI/papilot) | AI LaTeX 编辑器：在 PDF 上批注，由 Agent 改 `.tex`，按排版后的前后对比逐条审核 | 2026-11-18 | [笔记](../entries/PapilotAI-papilot.md) |
| [shanselman/gputaskman](https://github.com/shanselman/gputaskman) | 终端 GPU 任务管理器：按进程看显存/引擎占用，并估算本地大模型权重、KV cache 的显存构成 | 2026-11-25 | [笔记](../entries/shanselman-gputaskman.md) |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Jane Street 内部导出的 Agent Skill，目前为苏格拉底式私人导师 `socratic-tutor` | 2026-11-25 | [笔记](../entries/janestreet-agent_skills.md) |
| [huggingface/pybot](https://github.com/huggingface/pybot) | 千余 Agent 只用规则写出的纯 Python 聊天机器人，零依赖可跑，对比规则系统与小模型 | 2026-11-25 | [笔记](../entries/huggingface-pybot.md) |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 剖析出最慢的函数，让编程 Agent 只把这部分移植成 Rust，并用真实调用回放证明结果一致后再切换 | 2026-12-02 | [笔记](../entries/EL4CTEO-fast-anything.md) |
| [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) | 纯 CPU、8 GB 内存跑 27B 三值量化模型的推理引擎，OpenAI 兼容接口 | 2026-12-02 | [笔记](../entries/opensetlabs-openset-llm.md) |
| [TIGER-AI-Lab/WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench) | Agent 评测基准：浏览真实网站后逆向重建全栈版本，70 个网站、4.6 万隐藏用例 | 2026-12-02 | [笔记](../entries/TIGER-AI-Lab-WebsiteBench.md) |
| [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | 让 Agent 按「先算理论上限、交替对照测量、长上下文稳定性门槛」爬坡优化本地大模型推理速度的 Skill + 测速脚本 | 2026-12-09 | [笔记](../entries/sybil-solutions-inference-optimisation-skill.md) |
| [openai/mcpfs](https://github.com/openai/mcpfs) | 把 MCP 服务器挂载成只读文件系统，资源可 `cat`、工具变成 shell 命令（Linux FUSE / virtio-fs，demo 性质） | 2026-12-09 | [笔记](../entries/openai-mcpfs.md) |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | 单张 RTX 3060 Ti 从零训练 326M 模型的完整流水线：数据、预训练、SFT、终端聊天，附失败账本 | 2026-12-09 | [笔记](../entries/luka0x12-Lyra.md) |
| [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Datawhale 中文智能体学习手册《从零开始设计智能体》：Agent Loop、Harness、上下文与记忆，加六个专题项目和配套代码 | 2026-12-16 | [笔记](../entries/datawhalechina-how-agentic.md) |
| [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | 让编程 Agent 把臃肿仓库重写成只保留所选能力的 nano 版，并用冻结行为检查证明结果一致 | 2026-12-16 | [笔记](../entries/NVlabs-nanolize.md) |
| [TimeCopilot/timecopilot](https://github.com/TimeCopilot/timecopilot) | 预测 Agent：LLM 调度 Chronos、TimesFM、Moirai 等 30+ 时间序列基础模型，自然语言完成预测、对比与解释 | 2026-12-16 | [笔记](../entries/TimeCopilot-timecopilot.md) |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 纯 Rust 轻量无头 3D 建模引擎（CLI / WASM / MCP），面向 AI Agent 替代无头 Blender | 2026-12-23 | [笔记](../entries/wrong-nebula-sculta.md) |
| [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 编程 Agent 视频制作 Skill，132 套 Three.js / Canvas 模板零费用渲染 1080p 科普动画 | 2026-12-23 | [笔记](../entries/doorlessai-explainer-video.md) |
| [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) | DeepMind 开源 Lean 4 论文形式化集合与共享定理库 PaperLib | 2026-12-23 | [笔记](../entries/google-deepmind-formal-papers.md) |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 自托管的 AI 新闻雷达，按兴趣收集、筛选和去重信息，生成中英文简报 | 2026-12-30 | [笔记](../entries/Thysrael-Horizon.md) |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 用 AI 编程助手把学习主题做成可交互的浏览器教学游戏 | 2026-12-30 | [笔记](../entries/HKUDS-Game-Anything.md) |
| [marimo-team/marimo](https://github.com/marimo-team/marimo) | 响应式 Python 笔记本，以纯 Python 文件保存，可交互演示或作为应用分享 | 2026-12-30 | [笔记](../entries/marimo-team-marimo.md) |
