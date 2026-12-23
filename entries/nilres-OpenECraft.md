# nilres/OpenECraft

## 简介

用 Rust（egui/eframe）编写的开源电气 CAE 编辑器，在单一工程文件里打通器件级电气原理图、实时报表（BOM/端子图/接线表）与 3D 控制柜布局；原生支持 Windows/Linux/macOS 并可直接编译到浏览器 WASM 运行，还带 CLI 与 MCP Server。

## 适用场景

- 适合：电气控制与 PLC、电气制图等课程的课堂演示与实训（零安装浏览器版即可打开星-三角降压启动、自锁继电器、传送带 PLC 柜等 18 个循序渐进示例）；中小型控制柜原理图与 3D 柜内排布设计。
- 不适合：已有重度 EPLAN / AutoCAD Electrical 企业级器件库绑定、需要与现有 PLM/ERP 深度集成的大型工程团队。

## 快速用法

对照上游 README（2026-12-23，main；未在本机实测）：

- 零安装浏览器体验：直接打开 https://editor.openecraft.org ，通过 *File › New* 加载内置示例（如 Level 1 `lamp_circuit`、Level 2 `self_holding_relay`、Level 3 `star_delta_starter`、Level 4 `conveyor`、Level 6 `pump_station`）。
- 命令行创建示例工程：`list_examples`、`new_project --example star_delta_starter`（本地编译/发行包安装步骤与 MCP Server 接入参数见仓库文档，未核实）。

## 推荐理由

开源界长期缺少现代、跨平台且开箱即用的工业电气控制 CAE 工具（不同于侧重 PCB 的 KiCad）。OpenECraft 不仅覆盖原理图到 3D 控制柜排布与端子报表全流程，还内置 18 个从照明回路到星-三角启动、PLC 传送带、泵站单线图的教学级示例，且提供浏览器直开版本，极适合专科/本科电气课程备课。2026 年 10 月创建，入库时约 237 Star，近期活跃迭代；Apache-2.0。

## 入库日期

2026-12-23

## 源链接

https://github.com/nilres/OpenECraft

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
