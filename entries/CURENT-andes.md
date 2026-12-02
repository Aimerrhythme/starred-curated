# CURENT/andes

## 简介

田纳西大学 CURENT 研究中心的 Python 电力系统动态仿真库：潮流（牛顿–拉夫逊）、时域暂态稳定仿真、特征值（小干扰）分析、连续潮流和状态估计。模型用符号方程定义，自动生成数值代码、解析雅可比矩阵和 LaTeX 文档，内置 100 多个动态模型（GENROU、TGOV1、IEEEX1、REGCA1 等新能源二代模型）。

## 适用场景

- 适合：电力系统暂态稳定、低惯量频率响应、临界切除时间扫描等课程实验或毕设；需要直接读 PSS/E RAW/DYR、MATPOWER 算例；想用 Gymnasium 接口做强化学习阻尼控制研究。
- 不适合：只做稳态潮流或配电网批量计算（看已收录的 `e2nIEE/pandapower`、`PowerGridModel/power-grid-model`）；电磁暂态（EMT）级别的开关细节仿真。

## 快速用法

对照上游 README「Quick Start」（2026-12-02 版本，入库时最新标签 v2.0.0）：

```bash
pip install andes        # 或 conda install -c conda-forge andes
```

```python
import andes

ss = andes.load("ieee14.raw", addfile="ieee14.dyr", setup=False)
ss.add("Fault", bus=2, tf=1.0, tc=1.1)   # 2 号母线三相短路，1.0 s 发生、1.1 s 切除
ss.setup()
ss.PFlow.run()                           # 潮流
ss.TDS.run()                             # 时域仿真
ss.TDS.plt.plot(ss.GENROU.omega)         # 画发电机转速
```

`ieee14.raw` / `.dyr` 需自备或从安装包自带算例中取；获取自带算例的函数名此处未核实，见 https://docs.andes.app 教程。

## 推荐理由

开源暂态稳定工具里少有与商业软件对标验证过的：README 给出 NPCC 140 节点与 DSATools TSAT 结果一致、WECC 179 节点与 TSAT/PSS/E 高度吻合的对照。符号建模让「写方程 = 写模型 = 生成文档」，方便学生对照教材公式读懂调速器、励磁模型。2016 年起维护，入库时约 395 Star，GPL-3.0（GitHub 显示为 Other，LICENSE 正文为 GPLv3）。上周备选，本周核实后入库。

## 入库日期

2026-12-02

## 源链接

https://github.com/CURENT/andes

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
