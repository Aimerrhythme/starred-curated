# FreeOpcUa/opcua-asyncio

## 简介

Python 实现的 OPC UA（IEC 62541）客户端和服务端库，包名为 `asyncua`，基于 asyncio，并附带同步封装。

## 适用场景

- 适合：电力物联网和工业自动化实训中，与 PLC 或 OPC UA 服务端交换数据、订阅数据变化，或自行搭建 OPC UA 服务端。
- 不适合：设备只提供 Modbus 或 IEC 104 的场景（可分别使用已收录的 `pymodbus-dev/pymodbus`、`Fraunhofer-FIT-DIEN/iec104-python`）；不支持 WebSocket 和 HTTPS 传输。

## 快速用法

对照上游 [README](https://github.com/FreeOpcUa/opcua-asyncio#readme)（2026-12-30，master；未在本机实测）：

需要 Python >= 3.11：

```bash
uv pip install asyncua
```

以下示例连接本地服务端，读取指定节点并把数值加 1 后写回，只适合在测试服务端运行：

```python
import asyncio
from asyncua import Client, ua

async def main() -> None:
    async with Client(url="opc.tcp://localhost:4840/freeopcua/server/") as client:
        node = client.get_node(ua.NodeId.from_string("ns=2;i=2"))
        value = await node.read_value()
        await node.write_value(value + 1)

asyncio.run(main())
```

## 推荐理由

补齐了电力物联网笔记中的 OPC UA 一环，同时提供客户端、服务端和命令行读写、订阅工具，便于学生做本地联调。3.0 版本有不兼容的 API 变更，参考旧教程时要注意。

持续好评：仓库创建于 2018-08-02，近期仍持续维护。默认分支最近一次提交：2026-12-30 03:44（Asia/Shanghai），[a9280f1](https://github.com/FreeOpcUa/opcua-asyncio/commit/a9280f1242fcda37dcff17d097b7b040bb196446)。

## 入库日期

2026-12-30

## 许可证

LGPL-3.0（2026-12-30 核对上游许可证文件）。

## 星数

1,540 Star（查询日期：2026-12-30，GitHub API）。

## 源链接

https://github.com/FreeOpcUa/opcua-asyncio

## 是否已 Star

是（2026-12-30，PUT user/starred 返回 204，复查 GET 返回 204）。
