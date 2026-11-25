# huggingface/pybot

## 简介

Hugging Face 的实验：让 1000 多个 Agent 组成的集群只用 if-else、正则和查找表写一个聊天机器人，没有权重、不用训练。约 64 万行 Python，在 SmolTalkBench 上用 LLM 评审的胜率从 0% 爬到 26%，与 SmolLM-360M-Instruct 相当。

## 适用场景

- 适合：给学生对比「规则系统（ELIZA 式）vs 神经网络」的课堂演示；研究大规模 Agent 集群自动写代码、自动评测迭代的流程与产物。
- 不适合：真正当聊天助手用（知识面和推理都有限）；想读一份精简、可维护的规则引擎源码（代码量是 Agent 堆出来的）。

## 快速用法

对照上游 README「Try it out」（2026-11-25 版本），只需 Python 3.8+，无第三方依赖：

```bash
git clone https://github.com/huggingface/pybot
cd pybot
python -m pybot
python -m pybot -p "Why do onions make you cry?" -v   # 单问并显示是哪个模块作答
```

## 推荐理由

一个可以本地零依赖跑起来的「Agent 集群写软件」成品，`-v` 能看到每条回复来自哪个模块，适合讲规则系统的上限和自动化评测驱动开发。2026-11-12 开源，入库时约 1,180 Star，Apache-2.0，最近提交 2026-11-16（Asia/Taipei），属于近期 Star 上涨的一类。

## 入库日期

2026-11-25

## 源链接

https://github.com/huggingface/pybot

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
