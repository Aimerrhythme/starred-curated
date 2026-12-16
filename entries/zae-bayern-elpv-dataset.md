# zae-bayern/elpv-dataset

## 简介

光伏组件电致发光（EL）图像缺陷识别的公开基准数据集：从 44 块组件的高分辨率 EL 图中切出 2,624 张 300×300 的 8 位灰度电池片图像，已做尺寸、透视和镜头畸变校正，每张标注缺陷概率（0 / 1/3 / 2/3 / 1）和组件类型（单晶 mono / 多晶 poly）。配套 Python 包一行加载。

## 适用场景

- 适合：「光伏 + 深度学习」方向毕设的入门数据集（缺陷分类、单晶/多晶分组对比、类别不平衡处理、可解释性热力图）；机器学习课上用真实电气设备图像替代 MNIST 做 CNN 实验；讲 EL 检测原理时配实拍样例。
- 不适合：商业项目（图像为 CC BY-NC-SA 4.0，商用需联系作者）；需要像素级缺陷分割或缺陷类型细分标签的任务（只有整片缺陷概率）；组件级或电站级的发电量预测（用已收录的 `pvlib/pvlib-python`）。

## 快速用法

对照上游 README「Usage」（2026-12-16，master；PyPI `elpv-dataset` 1.0.0.post1），已在本机实际运行：

```bash
pip install elpv-dataset
```

```python
from elpv_dataset.utils import load_dataset

images, proba, types = load_dataset()
print(images.shape)   # (2624, 300, 300)
```

实测标签分布：缺陷概率 0 / 0.33 / 0.67 / 1 分别为 1508 / 295 / 106 / 715 张；mono 1074 张、poly 1550 张。做二分类时常见做法是把 ≥0.5 视为缺陷，这是习惯做法而非数据集规定。

## 推荐理由

电气专业的 ML 选题常缺「真实、带标注、体量适中」的图像数据，这个数据集 2018 年随 EU PVSEC 论文发布，之后在 Solar Energy 等期刊被大量引用，笔记本 CPU 就能训练小型 CNN，适合专科到本科的毕设难度。数据安装一行、无需注册下载，复现成本低。2018 年创建，入库时约 320 Star，12 月仍在维护（REUSE 合规、支持 Python 3.15），属于长期维护；图像 CC BY-NC-SA 4.0，代码 Apache-2.0（GitHub 未识别许可证，已核对 README 与 SPDX 头）。

## 入库日期

2026-12-16

## 源链接

https://github.com/zae-bayern/elpv-dataset

## 是否已 Star

是（2026-12-16，每周策展自动化代为点亮）。
