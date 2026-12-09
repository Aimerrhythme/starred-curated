# sogno-platform/dpsim

## 简介

亚琛工业大学 ACS 研究所主导的电力系统动态仿真求解库：C++ 内核 + Python 接口，支持电磁暂态（EMT）和动态相量（DP）两种建模域，自带潮流求解用于初始化，可实时运行（步长低至 50 μs），能读 IEC 61970 CIM/CGMES 模型，并经 VILLASnode 接入外部协议做硬件在环。

## 适用场景

- 适合：讲 EMT 与动态相量 / 机电暂态建模差别时做对比实验；研究生或本科毕设做逆变器、故障暂态、实时仿真与联合仿真；想读一个规范的开源 EMT 求解器源码。
- 不适合：只需要稳态潮流或机电暂态（用已收录的 `e2nIEE/pandapower`、`CURENT/andes` 更轻）；Windows 上要实时/VILLASnode 功能（官方 Windows wheel 不含，需 WSL2 或容器）。

## 快速用法

对照上游 README「Getting started」（2026-12-09，master 分支）：

```bash
pip install dpsim     # PyPI 当前 1.4.0，提供 CPython 3.10–3.14 的 Linux/Windows x86-64 wheel
```

最快的体验是 README 中的 Binder 徽章，在浏览器里打开 `examples/Index.ipynb` 交互式示例，无需本地安装。具体 Python API 以官方文档 https://sogno.energy/dpsim/ 为准（未核实，未实际运行）。

## 推荐理由

开源电力仿真里 EMT 方向的选择不多，DPsim 同时提供 EMT 和动态相量两域并支持实时，是 LF Energy SOGNO 项目的一部分，有 OpenSSF 最佳实践徽章和覆盖率统计。Star 数不高（入库时约 150），但 2020 年起持续维护、30 多位贡献者、11 月底仍有提交，属于长期维护、小众但专业；MPL-2.0。上周备选，本周核实后入库。

## 入库日期

2026-12-09

## 源链接

https://github.com/sogno-platform/dpsim

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
