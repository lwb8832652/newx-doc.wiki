# 移动端支付管理

> 原文：https://doc.iocoder.cn/pay/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的支付管理，重点说清楚两件事：支付模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-pay` 模块与 `/pay/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 交易管理：应用信息、支付订单、退款订单、回调通知、转账订单。
- 钱包管理：钱包余额、充值套餐、钱包流水。
- 接入示例：示例订单、示例提现。

![支付管理移动端](images/8b67d90e6009.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「支付管理」即可进入。

## 3. 代码位置

- 页面：`src/pages-pay/`
- 接口：`src/api/pay/`
