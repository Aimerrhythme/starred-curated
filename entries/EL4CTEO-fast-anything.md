# EL4CTEO/fast-anything

## 简介

「别把整个应用重写成 Rust，只重写慢的那 5%」：先对应用做性能剖析、按耗时和可移植性给函数排名，再让编程 Agent（Claude Code、Codex 等）只把热点函数移植成 Rust，用录下来的真实调用逐条回放验证结果一致后才切换，随时可退回原实现。支持 Python、JS/TS、Ruby、Java、Kotlin、Go、PHP、C/C++、C#、R、PowerShell。

## 适用场景

- 适合：Python 等脚本里有一两个纯计算热点（数值循环、字符串模糊匹配、批量数据处理）拖慢整体；想让 Agent 写加速代码，但要求有「回放 + 留出样本」的等价性证明，而不是凭感觉信任。
- 不适合：瓶颈在 I/O、数据库或网络；热点函数依赖复杂对象、全局状态或非确定性（README 说明只移植接受纯数据的顶层确定性函数）；已经用 NumPy 向量化得很好的代码，收益可能有限。

## 快速用法

对照上游 README「Install」「Use」（2026-12-02，v1.5.0）：

```bash
npm i -g @el4cteo/fast-anything        # 或：cargo install fast-anything
fast-anything doctor                    # 检查运行时与 Rust 工具链
fast-anything go --agent claude -- python app.py
```

也可分步：`scan -- python app.py` → `port` → `verify` → `enable` → `bench` → `report`；`FAST_ANYTHING_DISABLE=1` 随时切回原实现。

## 推荐理由

和「整体重写成 Rust」类工具相比，它把范围收窄到剖析出的热点，并把验证做成硬门槛：最多回放 500 条真实调用加 NaN/±inf/空值等边界，每 5 条留出 1 条不给 Agent 看，全部一致且单次调用更快才启用。对教学也有用：可以拿学生的 Python 仿真脚本演示「先测量、再优化、再证明等价」。2026-11-21 创建，入库时约 5,350 Star，属于近期 Star 激增；MIT 或 Apache-2.0 双许可。上周备选，本周核实后入库。

## 入库日期

2026-12-02

## 源链接

https://github.com/EL4CTEO/fast-anything

## 是否已 Star

是（2026-12-02，每周策展自动化代为点亮）。
