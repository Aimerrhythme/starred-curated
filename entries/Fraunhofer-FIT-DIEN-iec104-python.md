# Fraunhofer-FIT-DIEN/iec104-python

## 简介

弗劳恩霍夫 FIT 研究所的 Python 模块（PyPI 包名 `c104`），用几行代码模拟 IEC 60870-5-104 协议的 SCADA 主站（Client）和 RTU 子站（Server），底层基于 lib60870-C 与 pybind11，支持 TLS。

## 适用场景

- 适合：电力自动化 / 调度通信课程里演示 104 规约的总召唤、遥测上送、遥控下发；没有实物 RTU 时搭一个仿真子站，配合已收录的 `riclolsen/json-scada` 或抓包工具做实训；研究电网 ICT 行为与通信安全。
- 不适合：Modbus、IEC 61850 等其他协议（看已收录的 `suoten/ProtoForge`、`json-scada`）；需要宽松许可证嵌入闭源产品（GPL-3.0）。

## 快速用法

对照上游 README「Quick Start」（2026-12-02 版本，最新 release v2.2.1）：

```bash
pip install c104
```

```python
# 子站（RTU）：终端 A
import c104
server = c104.Server(ip="0.0.0.0", port=2404)
station = server.add_station(common_address=47)
station.add_point(io_address=11, type=c104.Type.M_ME_NC_1, report_ms=5000)  # 每 5 s 上送一个浮点遥测
server.start()
```

```python
# 主站（SCADA）：终端 B
import c104
client = c104.Client()
conn = client.add_connection(ip="127.0.0.1", port=2404, init=c104.Init.INTERROGATION)
station = conn.add_station(common_address=47)
point = station.add_point(io_address=11, type=c104.Type.M_ME_NC_1)
client.start()
```

脚本需保持运行（如末尾加循环等待）才能观察通信；更完整场景见仓库 `examples/` 与 https://iec104-python.readthedocs.io 。

## 推荐理由

104 规约是国内调度自动化与新能源场站远动的主流协议，但能直接用 Python 写主站/子站的开源库很少；它由研究所维护、文档齐全，接口贴近规约概念（公共地址、信息体地址、类型标识），适合给专科学生做「看得见报文」的实训。2023 年开源，入库时约 106 Star，近期（2026-11）仍有提交；GPL-3.0。上周备选，本周核实后入库。

## 入库日期

2026-12-02

## 源链接

https://github.com/Fraunhofer-FIT-DIEN/iec104-python

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
