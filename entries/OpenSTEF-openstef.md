# OpenSTEF/openstef

## 简介

LF Energy 旗下的开源短期能源预测框架（Open Short-Term Energy Forecasting），提供从数据预处理、特征工程、模型训练、概率（分位数）预测到回测评估的完整机器学习流水线，与具体模型无关（XGBoost、LightGBM、Chronos-2 基础模型等）。源自荷兰配电网运营商 Alliander 的生产实践。

## 适用场景

- 适合：负荷、光伏、风电出力的日内 / 日前预测教学与毕设；想看「工业级」能源预测流水线怎么做特征、怎么回测、怎么出分位数区间；对比传统 GBDT 和时间序列基础模型。
- 不适合：只想跑一个 LSTM 小例子（直接用 PyTorch 更轻）；Python 3.12 以下环境（4.x 要求 ≥3.12）。

## 快速用法

对照上游 README「How to Install」与 `examples/tutorials/`（2026-11-18 版本，4.x 单仓多包结构）：

```bash
pip install openstef            # core + models，CPU 版 XGBoost
git clone https://github.com/OpenSTEF/openstef.git
cd openstef && uv sync
# 打开 examples/tutorials/forecasting_quickstart.ipynb（另有 backtesting_quickstart、quantile_calibration 等）
```

4.0 做了整体重构，旧版（3.x）教程里的接口不一定适用，以对应版本文档为准。

## 推荐理由

和已收录的 `davidusb-geek/emhass`（家庭侧 ML 负荷预测 + 优化）互补：这里是电网运营商在用的预测框架，回测、分位数校准、模型可解释性都有现成教程，正好对应毕设里「光伏 / 负荷预测」一类选题的工程化参考。2021 年起持续维护，入库时约 180 Star，MPL-2.0。

## 入库日期

2026-11-18

## 源链接

https://github.com/OpenSTEF/openstef

## 是否已 Star

是（2026-11-18，每周策展自动化代为点亮）。
