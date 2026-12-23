# pymodbus-dev/pymodbus

## 简介

纯 Python 实现的全功能 Modbus 工业通信协议栈，同时支持同步与异步（asyncio）客户端和服务端，覆盖 TCP、RTU、ASCII、TLS 等传输方式，用于与 PLC、智能电表、逆变器及工业传感器通信。

## 适用场景

- 适合：电力物联网实训、PLC/智能电表/光伏逆变器数据采集脚本开发，以及在没有真实硬件时用 Python 快速搭一个本地 Modbus 模拟服务端供教学和毕设联调。
- 不适合：需要 IEC 60870-5-104（见已收录的 `Fraunhofer-FIT-DIEN/iec104-python`）、IEC 61850 或 OPC UA 等电力/工业高层规约的场景。

## 快速用法

对照上游 README.rst（2026-12-23，当前发布版本 v3.16.3；未在本机实测）：

- 安装（推荐 Python 3.11+）：

```bash
pip install pymodbus
```

- 如需串口（RTU/ASCII）支持：

```bash
pip install "pymodbus[serial]"
```

- 同步/异步客户端与模拟服务端代码示例见 https://pymodbus.readthedocs.io/ （注意 3.x 版本相对 2.x 有较多 API 变更，具体读写寄存器调用以 v3.16.3 文档为准，未核实）。

## 推荐理由

电力物联网与工业自动化里最绕不开的底层协议之一就是 Modbus。`pymodbus` 从 2011 年持续维护至今、发布到 v3.16.3，既有异步客户端又能一行起本地模拟器，学生无硬件也能跑通「电表/逆变器采集 → 清洗入库 → 机器学习预测」完整链路。入库时约 2,825 Star，长期维护；BSD-3-Clause。

## 入库日期

2026-12-23

## 源链接

https://github.com/pymodbus-dev/pymodbus

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
