# pybamm-team/PyBaMM

## 简介

Python 电池数学建模库（Python Battery Mathematical Modelling），内置 SPM、SPMe、DFN 等锂离子电池电化学模型，以及参数集、求解器和「实验」描述语言，几行代码就能仿真恒流放电、CC-CV 充电等工况下的端电压、浓度和温度。NumFOCUS 赞助项目。

## 适用场景

- 适合：储能 / 电动车课程里讲电池内部机理和充放电曲线；给 SOC / SOH 估计、BMS 算法或机器学习模型生成仿真数据；对比不同电池模型精度与速度。
- 不适合：只需要等效电路级的 BMS 嵌入式代码（看 foxBMS 一类）；电网级储能调度问题（用 PyPSA、emhass 更合适）。

## 快速用法

对照上游 README「Using PyBaMM」（2026-11-18 版本）：

```bash
pip install pybamm
```

```python
import pybamm

experiment = pybamm.Experiment(
    [("Discharge at C/10 for 10 hours or until 3.3 V",
      "Rest for 1 hour",
      "Charge at 1 A until 4.1 V",
      "Hold at 4.1 V until 50 mA",
      "Rest for 1 hour")] * 3
)
sim = pybamm.Simulation(pybamm.lithium_ion.DFN(), experiment=experiment)
sim.solve()
sim.plot()
```

## 推荐理由

开源电池建模里的事实标准：模型、参数、实验协议三者解耦，用自然语言式的实验字符串就能描述工况，非常适合课堂演示和批量造数据。2018 年起持续维护，入库时约 1,700 Star，BSD-3-Clause，补上了合集里「电池 / 储能机理」这一块空白。

## 入库日期

2026-11-18

## 源链接

https://github.com/pybamm-team/PyBaMM

## 是否已 Star

是（2026-11-18，每周策展自动化代为点亮）。
