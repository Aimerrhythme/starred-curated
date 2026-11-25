# shanselman/gputaskman

## 简介

终端里的「GPU 任务管理器」：按进程列出显存、GPU 引擎占用，并把它们和已加载的推理运行时、模型文件对应起来；对 GGUF 模型还能估算权重、KV cache、计算缓冲各占多少显存。支持 Windows（NVIDIA/AMD/Intel）、Linux/WSL 和 Apple Silicon macOS。

## 适用场景

- 适合：本地跑 llama.cpp / Ollama / 训练脚本时，想弄清「显存到底被谁占了、KV cache 占了多少、为什么有一部分落在系统内存」；实验室或教室多人共用一台 GPU 机器时排查占用。
- 不适合：云端 GPU 集群监控（作者明确说只管本机工作负载）；只用 CPU / NPU 推理。上游自称早期实验软件，模型识别和显存分解是估算值，不是测量值。

## 快速用法

对照上游 README「Install from PyPI」（2026-11-25 版本），需要 Python 3.11+：

```bash
uv tool install gputaskman   # 或：pipx install gputaskman
gputaskman                   # 也可用短命令 gtm
```

Windows 无 Python 可下 Releases 里的便携 ZIP，运行 `.\gputaskman.exe --once` 或 `--json` 拿一次性快照。

## 推荐理由

`nvidia-smi` 只告诉你「用了多少」，它尝试回答「被什么用了」，而且在 README 里把哪些是测量、哪些是推断写得很清楚，适合讲本地大模型推理的显存构成。2026-11-03 新开源，入库时约 3,760 Star，MIT，最近提交 2026-11-25（Asia/Taipei），属于近期 Star 激增的一类。

## 入库日期

2026-11-25

## 源链接

https://github.com/shanselman/gputaskman

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
