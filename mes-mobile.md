# 移动端 MES

> 原文：https://doc.iocoder.cn/mes/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 MES 系统，重点说清楚两件事：MES 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-mes` 模块与 `/mes/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 基础与生产：物料、客户、供应商、车间、工单、排产、报工、工艺等。
- 仓储与质量：入出库、领退料、库存、条码、批次、IQC、IPQC、OQC、RQC 等。
- 设备与排班：设备台账、点检保养、维修、班组、排班计划、工具台账等。

![MES 移动端](images/c8db22a9a9d0.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「MES 系统」即可进入。

## 3. 代码位置

- 页面：`src/pages-mes/`、`src/pages-statistics/mes/`
- 接口：`src/api/mes/`
