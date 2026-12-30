# amazon-science/chronos-forecasting

## 简介

Chronos 预训练时间序列预测模型的 Python 接口。Chronos-3 支持单变量、多变量及带协变量的预测，并输出概率预测结果。

## 适用场景

- 适合：为负荷、电价或新能源出力预测毕设建立预训练模型基线，与 LSTM、随机森林等方法比较。
- 不适合：教室电脑只有少量 CPU 资源却要直接运行官方示例的场景：示例使用 Chronos-3 base 和 CUDA；上游建议 CPU 使用更小的模型，CPU 调用方式未核实。

## 快速用法

对照上游 [README](https://github.com/amazon-science/chronos-forecasting#readme)（2026-12-30，main；未在本机实测）：

```sh
pip install "chronos-forecasting>=3.0"
pip install 'pandas[pyarrow]'
```

```python
import pandas as pd  # requires: pip install 'pandas[pyarrow]'
from chronos import Chronos3Pipeline

pipeline = Chronos3Pipeline.from_pretrained("amazon/chronos-3-base", device_map="cuda")

# Load historical target values and past values of covariates
context_df = pd.read_parquet("https://autogluon.s3.amazonaws.com/datasets/timeseries/electricity_price/train.parquet")

# (Optional) Load future values of covariates
test_df = pd.read_parquet("https://autogluon.s3.amazonaws.com/datasets/timeseries/electricity_price/test.parquet")
future_df = test_df.drop(columns="target")

# Generate predictions with covariates
pred_df = pipeline.predict_df(
    context_df,
    future_df=future_df,
    prediction_length=24,  # Number of steps to forecast
    quantile_levels=[0.001, 0.1, 0.5, 0.9, 0.999],  # Quantiles for probabilistic forecast
    id_column="id",  # Column identifying different time series
    timestamp_column="timestamp",  # Column with datetime information
    target="target",  # Column(s) with time series values to predict
)
```

## 推荐理由

官方最小示例就是电价预测，并能直接给出分位数区间，适合让学生理解点预测与概率预测的区别。与已收录的 TimeCopilot、OpenSTEF 相比，它提供的是模型本身的预测接口。预训练权重的许可证未单独核实。

持续好评：仓库创建于 2024-02-23，近期仍持续维护。默认分支最近一次提交：2026-12-29 02:47（Asia/Shanghai），[4d9f563](https://github.com/amazon-science/chronos-forecasting/commit/4d9f563ed54305dd3e9398bfbe543be57f05f5ca)。

## 入库日期

2026-12-30

## 许可证

Apache-2.0（2026-12-30 核对上游许可证文件）。 代码仓库许可证；预训练模型权重的许可证未核实。

## 星数

6,651 Star（查询日期：2026-12-30，GitHub API）。

## 源链接

https://github.com/amazon-science/chronos-forecasting

## 是否已 Star

是（2026-12-30，PUT user/starred 返回 204，复查 GET 返回 204）。
