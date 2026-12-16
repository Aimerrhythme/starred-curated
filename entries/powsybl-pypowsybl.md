# powsybl/pypowsybl

## 简介

LF Energy 旗下 PowSyBl（Power System Blocks）电力系统 Java 框架的 Python 接口，经 GraalVM 编译为原生库，`pip` 即装、无需本机 Java。提供电网模型、交直流潮流、安全分析（N-1）、灵敏度分析、短路计算，读写 CGMES、UCTE、MATPOWER、PSS/E 等交换格式，网络元件以 pandas DataFrame 读写，还能出单线图与网络拓扑图。

## 适用场景

- 适合：电力系统分析课上用 IEEE 算例演示潮流和 N-1 安全分析；需要读写欧洲 CGMES / UCTE 格式的项目；给潮流结果批量做特征，供机器学习（如 N-1 越限预测）使用。
- 不适合：只做教学用小算例且已在用 `e2nIEE/pandapower`（同类，纯 Python 更易读源码）；电磁暂态或动态仿真（用已收录的 `sogno-platform/dpsim`、`CURENT/andes`）；想改求解器底层的人需要去读 Java 版 `powsybl/powsybl-core`。

## 快速用法

对照上游 README「Getting started」（2026-12-16，main；PyPI 1.17.1），已在本机实际运行：

```bash
pip install pypowsybl
```

```python
import pypowsybl as pp

n = pp.network.create_ieee14()
results = pp.loadflow.run_ac(n)
print(results[0].status)      # ComponentStatus.CONVERGED
print(n.get_buses())          # 母线电压，pandas DataFrame
```

实测注意：1.17.1 中 `get_buses()` 的 `v_mag` 是有名值（kV，如 VL1_0 为 143.1），与 README 示例输出里的标幺值不同，以实际版本为准。安全分析、短路等其他 API 见 https://pypowsybl.readthedocs.io/ ，未实际运行（未核实）。

## 推荐理由

PowSyBl 是 LF Energy 基金会项目，核心库有 OpenSSF 最佳实践徽章和覆盖率统计；pypowsybl 让这套工业级框架在 Python 里一行安装就能用，和 pandapower 形成对照：一个是研究 / 教学友好的纯 Python，一个是工业级 Java 框架的 Python 入口，学生可以体会两种工程路线。上周备选 `powsybl/powsybl-core` 是纯 Java 库、需 JDK 21 + Maven 自行构建，不便教学，本周改收它的 Python 接口。2020 年创建，入库时约 110 Star，11 月底发布 v1.17.1、12 月仍有提交，属于长期维护；MPL-2.0。

## 入库日期

2026-12-16

## 源链接

https://github.com/powsybl/pypowsybl

## 是否已 Star

是（2026-12-16，每周策展自动化代为点亮）。
