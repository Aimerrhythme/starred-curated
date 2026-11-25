# gridstatus/gridstatus

## 简介

Grid Status 维护的 Python 库，直接从北美各 ISO/RTO（CAISO、ERCOT、PJM、MISO、SPP、NYISO、ISO-NE、IESO、AESO）以及美国 EIA、EPA 抓取电力市场数据：负荷、负荷预测、燃料结构、节点电价（日前/实时 LMP）、储能、辅助服务价格、并网排队等，返回 pandas DataFrame。

## 适用场景

- 适合：给负荷预测、电价预测（LEAR/DNN）、新能源出力分析等机器学习练习找真实、可复现的公开数据；课堂上演示节点电价、燃料结构的日内变化。
- 不适合：中国电网或电力市场数据（只覆盖北美）；需要统一字段和长期历史存档（那是其收费的托管 API）。部分数据源需 EIA 或 ERCOT 凭据。

## 快速用法

对照上游 README「Installation / Getting started」（2026-11-25 版本），需要 Python 3.11+：

```bash
pip install gridstatus
```

```python
from gridstatus import CAISO, Ercot, list_isos

list_isos()
fuel_mix = Ercot().get_fuel_mix("2024-06-01")
da_lmp = CAISO().get_lmp_day_ahead_hourly("2024-06-01")
print(fuel_mix.head())
```

日期按各 ISO 当地时区解释，做可复现实验时用固定日期。

## 推荐理由

把各 ISO 风格迥异的公开接口包成统一的 Python 方法，省掉写爬虫的时间，适合作为电力 + ML 课程的数据入口；和收集仓里的 `OpenSTEF/openstef`（预测流水线）可以前后衔接。2022 年起维护，入库时约 460 Star，BSD-3-Clause，最近提交 2026-11-25（Asia/Taipei），属于长期维护一类。

## 入库日期

2026-11-25

## 源链接

https://github.com/gridstatus/gridstatus

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
