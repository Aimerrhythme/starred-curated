# OpenEMS/openems

## 简介

开源能量管理系统（EMS）平台，围绕储能 + 可再生能源，并接入充电桩、热泵、电解槽、分时电价等。由三部分组成：现场运行、做设备通信与控制算法的 Edge，浏览器/手机实时界面 UI，以及汇聚多个站点的 Backend。FENECON 商用 FEMS 的底座。

## 适用场景

- 适合：讲工商业/户用储能 EMS 的真实软件架构（边缘控制 + 云端汇聚）；看「设备抽象 + 可复用控制算法」怎么写，做储能削峰、自发自用等控制策略的课程案例；有仿真开发环境，无实物也能起步。
- 不适合：只想跑优化算法或预测模型（看已收录的 `davidusb-geek/emhass`）；不熟悉 Java/OSGi 又想快速改代码的场景，上手门槛比 Python 项目高。

## 快速用法

上游 README 只给入口（2026-11-25 版本），具体命令未在 README 中给出、此处未核实：

- 在线体验：README 中的 Gitpod 实时演示链接 https://gitpod.io/#https://github.com/OpenEMS/openems
- 本地搭建：按官方 Getting Started 文档 https://openems.github.io/openems.io/openems/latest/gettingstarted.html 用仿真设备跑起 Edge 与 UI。

注意默认分支是 `develop`。

## 推荐理由

开源 EMS 里少有的工业级、有协会（OpenEMS Association，含高校与厂商）背书的项目，按月发布版本（入库时最新 2026.11.0，2026-10-31 发布），和 `evcc-io/evcc` 相比覆盖面更偏储能与工商业场景。2016 年起维护，入库时约 1,640 Star；Edge/Backend 为 EPL-2.0，UI 为 AGPL-3.0。上周备选，本周核实后入库。

## 入库日期

2026-11-25

## 源链接

https://github.com/OpenEMS/openems

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
