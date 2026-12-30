# 电气、电力与物联网智能

电力系统、能源、物联网，以及把机器学习用到这些数据上的开源项目。读条目时优先看三件事：数据从哪来、模型在回答什么现场问题、复现最少要准备什么。

本页只做索引。适用场景、快速用法和推荐理由写在 `entries/` 的单库笔记中。

| 仓库 | 简介 | 入库日期 | 详情 |
| --- | --- | --- | --- |
| [e2nIEE/pandapower](https://github.com/e2nIEE/pandapower) | 基于 pandas 的电力系统潮流/短路/状态估计库，兼容 MATPOWER 算例 | 2026-10-28 | [笔记](../entries/e2nIEE-pandapower.md) |
| [PyPSA/PyPSA](https://github.com/PyPSA/PyPSA) | 电力与多能源系统优化框架：经济调度、容量扩展规划 | 2026-10-28 | [笔记](../entries/PyPSA-PyPSA.md) |
| [Grid2op/grid2op](https://github.com/Grid2op/grid2op) | 电网运行序贯决策测试平台，强化学习调度实验与 L2RPN 竞赛底座 | 2026-10-28 | [笔记](../entries/Grid2op-grid2op.md) |
| [gridfm/gridfm-datakit](https://github.com/gridfm/gridfm-datakit) | 为电网机器学习/基础模型批量生成并校验潮流训练数据 | 2026-10-28 | [笔记](../entries/gridfm-gridfm-datakit.md) |
| [suoten/ProtoForge](https://github.com/suoten/ProtoForge) | 中文 Web 工业协议仿真（Modbus TCP、S7、OPC UA、BACnet 等），无实物 PLC 也能做通信实训 | 2026-10-28 | [笔记](../entries/suoten-ProtoForge.md) |
| [frangoteam/FUXA](https://github.com/frangoteam/FUXA) | Web SCADA/HMI，用 Modbus、OPC UA、MQTT、S7 画监控画面 | 2026-10-28 | [笔记](../entries/frangoteam-FUXA.md) |
| [davidmonterocrespo24/velxio](https://github.com/davidmonterocrespo24/velxio) | 浏览器仿真 Arduino / Pico / ESP32，用来预习单片机实验 | 2026-10-28 | [笔记](../entries/davidmonterocrespo24-velxio.md) |
| [sanny32/OpenModScan](https://github.com/sanny32/OpenModScan) | 开源 Modbus 主站调试工具，可替代 ModScan 连仿真从站 | 2026-10-28 | [笔记](../entries/sanny32-OpenModScan.md) |
| [pvlib/pvlib-python](https://github.com/pvlib/pvlib-python) | 光伏系统性能仿真工具箱：太阳位置、辐照、组件温度到逆变器出力 | 2026-11-04 | [笔记](../entries/pvlib-pvlib-python.md) |
| [PowerGridModel/power-grid-model](https://github.com/PowerGridModel/power-grid-model) | C++ 内核的配电网潮流/状态估计/短路库，适合批量场景计算 | 2026-11-04 | [笔记](../entries/PowerGridModel-power-grid-model.md) |
| [Power-Agent/PowerMCP](https://github.com/Power-Agent/PowerMCP) | 电力系统软件的 MCP 服务器合集，让大模型调用 PowerWorld、OpenDSS、pandapower | 2026-11-04 | [笔记](../entries/Power-Agent-PowerMCP.md) |
| [SanPen/VeraGrid](https://github.com/SanPen/VeraGrid) | 带 GUI 的 Python 电力系统规划仿真软件（原 GridCal）：潮流、短路、动态、随机潮流、CGMES | 2026-11-11 | [笔记](../entries/SanPen-VeraGrid.md) |
| [davidusb-geek/emhass](https://github.com/davidusb-geek/emhass) | 家庭能量管理：线性规划/MPC 排光伏、储能和可延迟负荷，内置 ML 负荷预测 | 2026-11-11 | [笔记](../entries/davidusb-geek-emhass.md) |
| [riclolsen/json-scada](https://github.com/riclolsen/json-scada) | 开源 SCADA/协议网关，支持 IEC 61850、IEC 104、DNP3、ICCP，适合变电站通信实训 | 2026-11-11 | [笔记](../entries/riclolsen-json-scada.md) |
| [OpenSTEF/openstef](https://github.com/OpenSTEF/openstef) | LF Energy 短期能源预测框架：负荷/光伏/风电的特征工程、概率预测与回测流水线 | 2026-11-18 | [笔记](../entries/OpenSTEF-openstef.md) |
| [pybamm-team/PyBaMM](https://github.com/pybamm-team/PyBaMM) | Python 锂电池电化学建模（SPM/DFN），几行代码仿真充放电实验，可给 SOC/SOH 算法造数据 | 2026-11-18 | [笔记](../entries/pybamm-team-PyBaMM.md) |
| [evcc-io/evcc](https://github.com/evcc-io/evcc) | 本地运行的充电桩控制与家庭能量管理：按光伏余电、电价、储能调度充电，支持 OCPP/SunSpec/EEBus/Modbus | 2026-11-18 | [笔记](../entries/evcc-io-evcc.md) |
| [PyPSA/atlite](https://github.com/PyPSA/atlite) | 把 ERA5 等气象数据转换成风电/光伏出力、容量因子、水电来水等区域时间序列 | 2026-11-25 | [笔记](../entries/PyPSA-atlite.md) |
| [OpenEMS/openems](https://github.com/OpenEMS/openems) | 工业级开源能量管理系统：Edge 现场控制 + UI + Backend，围绕储能、光伏、充电桩、热泵 | 2026-11-25 | [笔记](../entries/OpenEMS-openems.md) |
| [gridstatus/gridstatus](https://github.com/gridstatus/gridstatus) | 从北美各 ISO 及 EIA/EPA 抓取负荷、燃料结构、节点电价等电力市场数据，返回 pandas | 2026-11-25 | [笔记](../entries/gridstatus-gridstatus.md) |
| [CURENT/andes](https://github.com/CURENT/andes) | Python 电力系统动态仿真：潮流、暂态稳定时域仿真、特征值分析，符号建模，读 PSS/E 算例 | 2026-12-02 | [笔记](../entries/CURENT-andes.md) |
| [oemof/oemof-solph](https://github.com/oemof/oemof-solph) | 能源系统 LP/MILP 模型生成器：电热气储多能流的调度与容量规划 | 2026-12-02 | [笔记](../entries/oemof-oemof-solph.md) |
| [Fraunhofer-FIT-DIEN/iec104-python](https://github.com/Fraunhofer-FIT-DIEN/iec104-python) | Python 模拟 IEC 60870-5-104 主站与 RTU 子站，适合远动规约实训 | 2026-12-02 | [笔记](../entries/Fraunhofer-FIT-DIEN-iec104-python.md) |
| [linjiejim/ohmwork](https://github.com/linjiejim/ohmwork) | 中文交互式电子电路课：57 节课从欧姆定律到射频与 PCB，每个概念配可拖动参数的仿真小实验 | 2026-12-09 | [笔记](../entries/linjiejim-ohmwork.md) |
| [Akkudoktor-EOS/EOS](https://github.com/Akkudoktor-EOS/EOS) | 户用能源优化系统：按光伏、电池、电动车、热泵和动态电价出最优计划，经 REST API 交给 Home Assistant 等执行 | 2026-12-09 | [笔记](../entries/Akkudoktor-EOS-EOS.md) |
| [sogno-platform/dpsim](https://github.com/sogno-platform/dpsim) | C++/Python 电力系统动态仿真库：EMT 与动态相量双域、实时运行、读 CIM/CGMES | 2026-12-09 | [笔记](../entries/sogno-platform-dpsim.md) |
| [zae-bayern/elpv-dataset](https://github.com/zae-bayern/elpv-dataset) | 光伏电池片电致发光（EL）图像缺陷数据集：2,624 张带缺陷概率标注，`pip` 一行加载，适合 CNN 毕设 | 2026-12-16 | [笔记](../entries/zae-bayern-elpv-dataset.md) |
| [powsybl/pypowsybl](https://github.com/powsybl/pypowsybl) | LF Energy PowSyBl 框架的 Python 接口：潮流、N-1 安全分析、短路，读写 CGMES/UCTE/MATPOWER，结果为 DataFrame | 2026-12-16 | [笔记](../entries/powsybl-pypowsybl.md) |
| [GridProtectionAlliance/openPDC](https://github.com/GridProtectionAlliance/openPDC) | 开源相量数据集中器：按 GPS 时标对齐多路 PMU 同步相量（C37.118 等），自带历史库，讲 WAMS 可装来演示 | 2026-12-16 | [笔记](../entries/GridProtectionAlliance-openPDC.md) |
| [nilres/OpenECraft](https://github.com/nilres/OpenECraft) | Rust 开源电气 CAE 编辑器：原理图、报表与 3D 控制柜布局，支持桌面与浏览器 WASM | 2026-12-23 | [笔记](../entries/nilres-OpenECraft.md) |
| [citylearn-project/CityLearn](https://github.com/citylearn-project/CityLearn) | LF Energy 开源建筑与微电网能源协调/需求响应 Gymnasium 强化学习环境 | 2026-12-23 | [笔记](../entries/citylearn-project-CityLearn.md) |
| [pymodbus-dev/pymodbus](https://github.com/pymodbus-dev/pymodbus) | Python 全功能 Modbus 同步/异步协议栈（TCP/RTU/ASCII/TLS），支持电表与 PLC 采集及模拟 | 2026-12-23 | [笔记](../entries/pymodbus-dev-pymodbus.md) |
| [Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE) | 面向电力电子的开源桌面工作台，集成原理图、PCB、三维装配、仿真与可选 Agent | 2026-12-30 | [笔记](../entries/Open-Power-Electronics-OpenPE.md) |
| [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) | 预训练时间序列预测模型，支持带协变量的单变量、多变量概率预测 | 2026-12-30 | [笔记](../entries/amazon-science-chronos-forecasting.md) |
| [FreeOpcUa/opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) | Python 的 OPC UA 客户端与服务端库，支持异步和同步接口 | 2026-12-30 | [笔记](../entries/FreeOpcUa-opcua-asyncio.md) |
