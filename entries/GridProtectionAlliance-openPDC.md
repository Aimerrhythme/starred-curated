# GridProtectionAlliance/openPDC

## 简介

Grid Protection Alliance（GPA）维护的开源相量数据集中器（PDC）：接收输电线路上多个 PMU 送来的同步相量数据流，按 GPS 时标对齐后转发给上层应用或写入历史库。支持 IEEE C37.118、IEC 61850-90-5、IEEE 1344、BPA PDCstream、F-NET、SEL Fast Message 等规约，自带 openHistorian 历史库和延迟、数据质量、时标错误等统计。

## 适用场景

- 适合：讲广域测量系统（WAMS）、PMU / PDC 架构和 C37.118 规约时，让学生看到真实系统的配置界面与数据流；毕设做同步相量数据采集、低频振荡监测前的数据平台搭建；对比已收录的 `riclolsen/json-scada`（SCADA 侧）理解两套采集体系的差别。
- 不适合：只想要一份 PMU 离线数据做算法（直接找公开数据集更快）；轻量 Python 脚本场景（openPDC 是 .NET 4.8 服务程序，需配数据库）；Linux 上开箱即用（POSIX 需按发布说明另行部署）。

## 快速用法

对照上游 README「Deployment」「Requirements」（2026-12-16，master）：

- Windows：从 Releases 下载安装包，运行 `openPDCSetup.msi` 按向导安装；需要 .NET 4.8+，数据库可用内置 SQLite（小规模）或 SQL Server / MySQL / PostgreSQL 等。
- 也有 Docker 镜像 `gridprotectionalliance/openpdc`（Docker Hub）。
- 入门文档：仓库内 `Source/Documentation/wiki/Getting_Started.md`。

注意：GitHub 上最新正式版是 v2.9.148（2022-04），更新的是 v2.9.318 预发布（2024-06）及官网 nightly build；主分支 12 月仍在推进 v2.9.507 构建。安装与配置步骤未实际运行（未核实）。

## 推荐理由

PMU / 同步相量是电力系统自动化课程绕不开的内容，但开源可用的 PDC 很少；openPDC 规约覆盖全、文档成体系（含 C37.244 PDC 需求说明），是课堂上能真正装起来演示的那一个。2015 年迁到 GitHub、主分支至今每周都有提交，属于长期维护、小众但专业；入库时约 160 Star；MIT。上周备选，本周核实后入库。

## 入库日期

2026-12-16

## 源链接

https://github.com/GridProtectionAlliance/openPDC

## 是否已 Star

是（2026-12-16，每周策展自动化代为点亮）。
