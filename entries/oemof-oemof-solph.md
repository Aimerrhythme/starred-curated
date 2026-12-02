# oemof/oemof-solph

## 简介

开放能源建模框架 oemof 的核心包：把电、热、气、储能、转换设备抽象成母线（Bus）和组件，自动生成线性规划 / 混合整数规划（LP/MILP）模型，用于能源系统的运行优化与投资规划。

## 适用场景

- 适合：园区综合能源、微电网、风光储 + 热泵的容量配置与调度优化；毕设里需要「建一个多能流优化模型」但不想手写全部约束；与 `PyPSA/PyPSA` 对照讲能源系统建模的两种思路（oemof 更偏扇区耦合与组件化）。
- 不适合：需要交流潮流、电压约束等电网物理细节（换 pandapower / PyPSA）；只想要现成的家庭能量管理（看已收录的 `davidusb-geek/emhass`）。

## 快速用法

对照上游 README「Installation」（2026-12-02，v0.6.7）：

```bash
pip install "oemof.solph[solver]"   # 同时装上 HiGHS 和 CBC 求解器
oemof_installation_test              # 检查求解器是否可用
```

建模入门建议直接跑仓库 `examples/` 与 `tutorials/` 目录里的示例（如基础的电力调度例子），具体文件名与 API 以 https://oemof-solph.readthedocs.io 当前版本为准，此处未逐行核实。注意默认分支是 `dev`。

## 推荐理由

2015 年起维护的老牌能源系统建模框架，有 oemof e.V. 协会和多所德国高校参与，入库前一周（2026-11-20）刚发布 v0.6.7，文档与示例齐全；`[solver]` 选项把开源求解器一起装好，降低了学生入门门槛。入库时约 434 Star，MIT（REUSE 规范，许可证在 `LICENSES/`，因此 GitHub 未识别）。上周备选，本周核实后入库。

## 入库日期

2026-12-02

## 源链接

https://github.com/oemof/oemof-solph

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
