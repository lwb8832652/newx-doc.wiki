# 移动端 WMS

> 原文：https://doc.iocoder.cn/wms/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 WMS 系统，重点说清楚两件事：WMS 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-wms` 模块与 `/wms/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 工作台：库存概览、单据汇总等常用信息。
- 主数据与库存：仓库、往来企业、商品、库存统计、库存流水。
- 仓库单据：入库、出库、移库、盘库。

![WMS 移动端](images/745f713a9ac9.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「WMS 系统」即可进入。

## 3. 代码位置

- 页面：`src/pages-wms/`、`src/pages-statistics/wms/`
- 接口：`src/api/wms/`
