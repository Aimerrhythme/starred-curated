# luka0x12/Lyra

## 简介

一个 14 岁作者在单张 RTX 3060 Ti（8 GB 显存）上从零训练的 326M 参数 decoder-only Transformer（Lyra-326M）的完整代码：流式数据构建、预训练、SFT 指令微调、终端聊天界面，外加记录 9 个大坑的「失败账本」。

## 适用场景

- 适合：给学生讲「大模型从数据到对话到底经过哪几步」的可读范例，模型代码含 RMSNorm、SwiGLU、QK-norm；带毕设学生评估「一张消费级显卡能训到什么程度」；`docs/architecture.md` 的失败账本（损失显示放大 8 倍、断点续训回退、CUDA Graph 与梯度累积冲突）适合当调试案例。
- 不适合：要一个能用的中文助手（数据以英文 FineWeb-Edu、Cosmopedia 为主，规模只有 326M）；商用（权重为 CC-BY-NC-4.0）。

## 快速用法

对照上游 README「Running Locally」（2026-12-09，main）：不训练、直接下载 Hugging Face 上的指令模型聊天。HF 仓库中 `chat.py`、`model.py`、`model.safetensors`、分词器文件已核对存在，命令未实际运行：

```bash
git clone https://huggingface.co/luka0x12/Lyra-326M-Instruct
cd Lyra-326M-Instruct
pip install torch sentencepiece safetensors numpy
python chat.py
```

想复现训练看 GitHub 仓库的 `data.py` → `train.py` → `sft_data.py` → `instruct.py`。

## 推荐理由

和 nanoGPT 一类教学仓库相比，它多了「真实受限硬件上的全程记录」：约 180 小时、57 kWh、64 亿 token、验证困惑度 10.19，每个数字都能拿来做课堂上的算力与能耗估算（也和电气专业的「用电量」话题接得上）。2026-12-02 创建，入库时约 1,900 Star，属于近期 Star 激增；代码 Apache-2.0，权重 CC-BY-NC-4.0，自制 SFT 数据 CC0。

## 入库日期

2026-12-09

## 源链接

https://github.com/luka0x12/Lyra

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
