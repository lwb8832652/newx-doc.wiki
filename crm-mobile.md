# 移动端 CRM

> 原文：https://doc.iocoder.cn/crm/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 CRM 系统，重点说清楚两件事：CRM 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-crm` 模块与 `/crm/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 销售业务：待办、线索、客户、联系人、公海、商机、合同、回款和产品等。
- 数据统计：客户分析、销售漏斗、员工业绩、产品分析、排行榜等。
- 系统配置：产品分类、商机状态、客户限制、公海、合同和业绩目标配置。

![CRM 移动端](images/663ac8062011.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「CRM 系统」即可进入。

## 3. 代码位置

- 页面：`src/pages-crm/`、`src/pages-statistics/crm/`
- 接口：`src/api/crm/`
