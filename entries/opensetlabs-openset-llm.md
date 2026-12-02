# opensetlabs/openset-llm

## 简介

只用普通 x86 CPU、8 GB 内存跑 27B 级大模型的推理引擎：在 PrismML 的 llama.cpp 分支上重写矩阵乘内核与运行时，当前运行三值量化的 Bonsai-2-27B（约 5.95 GB），并提供 OpenAI 兼容 API 和聊天页面。

## 适用场景

- 适合：没有独显的办公机、机房电脑或云上纯 CPU 实例上，想本地跑一个较大模型做问答、抽取、Agent 实验，且不愿按 token 付费；作为课堂上讲「量化、内核、KV cache 如何决定推理速度」的实测案例。
- 不适合：需要自选任意模型（入库时只支持这一款模型）；macOS / ARM 或不带 AVX2 的老 CPU；对答案质量要求高的生产场景（三值量化模型的能力上限需自行评估）。

## 快速用法

对照上游 README「Quick start」（2026-12-02，v0.3.5）。安装脚本会下载约 7.3 GB 模型，建议先读一遍 `get.sh`：

```bash
curl -fsSL https://raw.githubusercontent.com/opensetlabs/openset-llm/main/get.sh | bash
openset-llm          # 打开本地聊天页；同时提供 OpenAI 兼容接口
```

要求 Linux 或 WSL2（glibc ≥ 2.35）、x86-64 且至少 AVX2，空闲内存 8 GB；最快路径需要 AVX-512（Intel Ice Lake / AMD Zen 4 及以上）。也有容器镜像 `ghcr.io/opensetlabs/openset-llm` 与源码构建方式，见 README。

## 推荐理由

多数本地推理方案默认你有 GPU 或 24 GB 以上内存；它把目标硬件定在「已经拥有的普通 CPU」，并公开了对比 ik_llama.cpp 等引擎的测速方法、GSM8K/编码准确率前后对照与复现脚本，数字可以自己验证。2026-11-13 创建，入库时约 3,100 Star，属于近期 Star 激增；MIT。测速数字为上游自报，入库时未在本机复现。

## 入库日期

2026-12-02

## 源链接

https://github.com/opensetlabs/openset-llm

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
