# 移动端 ERP

> 原文：https://doc.iocoder.cn/erp/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 ERP 系统，重点说清楚两件事：ERP 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-erp` 模块与 `/erp/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 产品与采购：产品、分类、单位、供应商、采购订单、入库和退货。
- 销售与库存：客户、销售订单、出库、退货、库存、调拨和盘点。
- 财务与统计：结算账户、付款单、收款单，以及 ERP 首页统计。

![ERP 移动端](images/e1d61f957c5f.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「ERP 系统」即可进入。

## 3. 代码位置

- 页面：`src/pages-erp/`、`src/pages-statistics/erp/`
- 接口：`src/api/erp/`
