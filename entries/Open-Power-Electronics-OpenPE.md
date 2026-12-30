# Open-Power-Electronics/OpenPE

## 简介

面向电力电子设计的开源桌面工作台，在同一界面中处理原理图、PCB 布局和三维装配，支持 ngspice 瞬态仿真与控制环仿真，也可让 AI Agent 提出修改供用户审阅。

## 适用场景

- 适合：电力电子课程中对照原理图和 PCB 分析变换器；打开或编辑 KiCad 工程，或导入 Altium Designer 设计的副本。
- 不适合：需要将仿真结果直接用于产品认证或量产验证的场景；上游注明仿真仅用于设计分析，制作硬件前应阅读各示例的验证限制。

## 快速用法

对照上游 [README](https://github.com/Open-Power-Electronics/OpenPE#readme)（2026-12-30，main；未在本机实测）：

1. 从 [GitHub Releases](https://github.com/Open-Power-Electronics/OpenPE/releases) 下载对应平台的版本，支持 Windows x64、macOS arm64 和 Linux x64。安装要求见 [安装说明](https://github.com/Open-Power-Electronics/OpenPE/blob/main/docs/DEVELOPMENT.md#install-the-app)。
2. 在 **Home → Examples** 打开 EMC Flyback 示例，先追踪一次侧回路，再对照 Schematic 和 Layout 中的同一元件，最后在 Assembly 查看外壳。
3. 修改示例前使用 **Save as** 保留原示例。打开自己的 KiCad 工程时，使用 **Open project** 选择 `.kicad_pro` 或 `.kicad_pcb`。

编辑和受支持的仿真不依赖 Agent。从源码运行的具体命令未核实。

## 推荐理由

已收录的 `nilres/OpenECraft` 侧重于电气原理图和控制柜；OpenPE 更专注电力电子电路板，内置 Buck、Flyback 等可编辑示例，适合把电路原理和实际 PCB 放在一起讲。

近期 Star 激增：2026-12-23 至 2026-12-30（UTC 日期，12-30 为查询时的部分数据）新增 344 Star。默认分支最近一次提交：2026-12-29 22:25（Asia/Shanghai），[ce32ef1](https://github.com/Open-Power-Electronics/OpenPE/commit/ce32ef122d729890365785e25450585bc5916dda)。

## 入库日期

2026-12-30

## 许可证

Apache-2.0（2026-12-30 核对上游许可证文件）。

## 星数

624 Star（查询日期：2026-12-30，GitHub API）。

## 源链接

https://github.com/Open-Power-Electronics/OpenPE

## 是否已 Star

是（2026-12-30，PUT user/starred 返回 204，复查 GET 返回 204）。
