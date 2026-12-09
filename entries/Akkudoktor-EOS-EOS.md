# Akkudoktor-EOS/EOS

## 简介

德国社区项目 Akkudoktor 的家庭能源优化系统（EOS）：根据光伏、电池、电动车、家电、热泵和实时电价，生成按时段的最优充放电与用电计划，通过 REST API 和 Web 仪表盘（EOSdash）提供给 Home Assistant、Node-RED、evcc 等家庭自动化系统执行。内置光伏、负荷、电价预测模块。

## 适用场景

- 适合：讲户用「光伏 + 储能 + 电动车 + 动态电价」的日前优化调度；给储能调度、负荷预测类毕设找一个有真实用户的参考实现；对比不同优化算法（新版 OHMRAKEL42 与旧的遗传算法接口）对电费的影响。
- 不适合：直接控制设备（README 明确 EOS 只出计划，必须接入家庭自动化系统执行）；不想折腾配置的用户；电网侧调度问题。

## 快速用法

对照上游 README「Start with Docker」（2026-12-09，main），未实际运行：

```bash
docker run -d --name akkudoktoreos \
  -p 8503:8503 -p 8504:8504 \
  -e EOS_SERVER__HOST=0.0.0.0 \
  -e EOS_SERVER__EOSDASH_HOST=0.0.0.0 \
  -e EOS_SERVER__EOSDASH_PORT=8504 \
  akkudoktor/eos:latest
# API 文档 http://localhost:8503/docs，仪表盘 http://localhost:8504
```

README 原命令还带 `OPENBLAS_NUM_THREADS=1` 等线程变量和 ulimit / seccomp 参数，照抄更稳。源码方式：`pip install -e .` 后 `python -m akkudoktoreos.server.eos`（模块路径已核对存在）。

## 推荐理由

和已收录的 `davidusb-geek/emhass`（LP/MPC 优化）、`evcc-io/evcc`（充电控制）、`OpenEMS/openems`（工业 EMS）同属户用/园区能量管理一线，EOS 的特点是「只做优化、通过 API 出计划」，边界清楚，方便拿来和 emhass 做算法对比。2024 年起维护，近一个多月仍有 90 余次提交、40 多位贡献者，入库时约 1,700 Star，属于长期维护；Apache-2.0（GitHub 识别为 NOASSERTION，已核对 LICENSE 文件为 Apache 2.0 文本加版权声明）。上周备选，本周核实后入库。

## 入库日期

2026-12-09

## 源链接

https://github.com/Akkudoktor-EOS/EOS

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
