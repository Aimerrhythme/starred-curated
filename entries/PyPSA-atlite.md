# PyPSA/atlite

## 简介

把气象数据转换成能源系统数据的 Python 库：由风速、辐照、气温、径流算出各区域的风电/光伏出力时间序列、容量因子、水电来水和供暖需求等。基于 xarray + dask 分块处理，内存占用小；PyPSA-Eur 等模型用它生成时间序列。

## 适用场景

- 适合：为风光出力预测、储能配置、容量规划等课题准备「物理一致」的出力曲线；从 ERA5 再分析数据生成按省/区域聚合的风电容量因子，作为机器学习模型的输入或基线。
- 不适合：单站点短期功率预测（它做的是基于再分析数据的转换，不是预测模型）；没法注册 ERA5（Copernicus）账号又没有其他气象数据源。

## 快速用法

对照上游 README「Installation / Example」（2026-11-25 版本），需要 Python 3.11+；下载 ERA5 需免费账号：

```bash
pip install atlite   # 或：conda install -c conda-forge atlite
```

```python
import atlite
import geopandas as gpd

cutout = atlite.Cutout(path="germany-2023-01.nc", module="era5-edh",
                       x=slice(5.5, 15.5), y=slice(47, 55.5), time="2023-01")
cutout.prepare()
regions = gpd.read_file("regions.geojson").set_index("name")
wind = cutout.wind(turbine="Vestas_V112_3MW", shapes=regions,
                   per_unit=True, aggregate_time=None)
```

## 推荐理由

和已收录的 `PyPSA/PyPSA`（系统优化）、`pvlib/pvlib-python`（单个光伏系统）形成链条：atlite 负责大范围「天气 → 出力」这一步，有 JOSS 论文可引用。2016 年起维护，入库时约 410 Star，代码 MIT，最近提交 2026-11-23（v0.7.0 发布于 2026-10-07），属于长期维护一类。上周备选，本周核实后入库。

## 入库日期

2026-11-25

## 源链接

https://github.com/PyPSA/atlite

## 是否已 Star

是（2026-11-25，每周策展自动化代为点亮）。
