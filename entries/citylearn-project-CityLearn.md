# citylearn-project/CityLearn

## 简介

LF Energy 旗下开源 Gymnasium 环境，用于建筑群与能源社区的分布式能源协调和需求响应仿真，内置光伏、储能电池、电动汽车、温控器与柔性负荷，可在同一场景与统一 KPI 下对比规则控制、MPC 与强化学习算法。

## 适用场景

- 适合：指导微电网/综合能源系统结合强化学习（RL）或多智能体协同控制的本科毕业设计与科研实验；在公开基准数据集上公平对比不同调度策略的削峰填谷、电费与碳排 KPI。
- 不适合：需要交流潮流计算、母线电压越限校验或电磁暂态仿真的电网侧研究（应配合已收录的 `e2nIEE/pandapower`、`powsybl/pypowsybl` 或 `CURENT/andes`）。

## 快速用法

对照上游 README（2026-12-23，master；未在本机实测）：

- 安装（需 Python >= 3.10）：

```bash
pip install citylearn
```

- 首个社区仿真与自定义控制器教程见 https://www.citylearn.net/quickstart.html ，浏览器可视化界面见 https://citylearnui.netlify.app/ ；具体 Gymnasium 环境初始化与数据集名称参数未在本机运行（未核实）。

## 推荐理由

LF Energy Sandbox 项目并获得 OpenSSF 最佳实践徽章，把「微电网/建筑光储充+需求响应」封装成标准 Gymnasium 接口与公开数据集，省去学生从零拼凑仿真环境和评价指标的成本，与光伏/储能预测、负荷聚类等机器学习毕设方向高度互补。2019 年创建，入库时约 675 Star，近期持续维护；MIT。

## 入库日期

2026-12-23

## 源链接

https://github.com/citylearn-project/CityLearn

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
