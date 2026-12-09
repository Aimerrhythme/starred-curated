# linjiejim/ohmwork

## 简介

中文交互式电子电路课（网站 + 开源代码）：57 节课从欧姆定律讲到射频与 PCB 设计，每个概念配一个可拖动参数的小实验，改一个值，算式、曲线、波形同步变化；最后按功能拆读 Arduino Uno、Raspberry Pi Pico、ESP32-DevKitC 三块开源板。免注册，手机可用。

## 适用场景

- 适合：电路基础、模拟/数字电子技术课的课前预习与课堂演示（如谐波滑块合成方波、RC 充放电）；专科学生零基础入门；单片机课前用「拆板子」章节读懂开发板原理图；自带 12 个计算器和符号速查。
- 不适合：电力系统、电机、电力电子主电路等强电内容（课程偏电子电路）；需要 SPICE 级精确仿真或自定义电路（那类用 Falstad、LTspice、ngspice）。

## 快速用法

直接打开 https://ohmwork.linjiejim.com 学习（对照上游 README，2026-12-09）。

本地运行（README 给出，未核实：依赖作者发布在 GitHub Releases 的 `jim-learn` 工具包；开发端口以 `src/site/site.config.ts` 为准，README 写的是 5273）：

```bash
npm install
npm run dev    # http://localhost:5273
```

## 推荐理由

和已收录的 `davidmonterocrespo24/velxio`（单片机仿真）、`logisim-evolution`（数字逻辑）相比，它是完整的中文「课程」而不只是仿真器：每节有一分钟动画和小题，难度梯度清楚，适合直接布置给学生。作者另有系统设计、工业建模的同系列课程。2026-11-24 创建、仍在频繁提交，入库时约 1,600 Star，属于近期 Star 激增；MIT（拆板子中改绘自厂家设计的部分沿用原许可）。

## 入库日期

2026-12-09

## 源链接

https://github.com/linjiejim/ohmwork

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
