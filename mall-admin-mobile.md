# 移动端商城管理

> 原文：https://doc.iocoder.cn/mall/admin-mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的商城管理，重点说清楚两件事：商城模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套商城后端模块与 `/product/**`、`/trade/**`、`/promotion/**` 等接口，移动端只是换了一层 UI。
- 说明：本文介绍的是供运营人员使用的商城管理端。面向会员购物的商城移动端，请查看 [《商城演示》](mall-preview) 文档。

## 1. 移动端功能

- 商品与交易：商品、分类、品牌、属性、评论、订单、售后、配送等。
- 营销与分销：优惠券、秒杀、拼团、砍价、满减送、积分商城、分销等。
- 运营与统计：商城首页、客服会话、装修、文章、Banner、交易和商品统计等。

![商城管理移动端](images/f96cde7b59a5.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「商城系统」即可进入。

## 3. 代码位置

- 页面：`src/pages-mall/`、`src/pages-statistics/mall/`
- 接口：`src/api/mall/`
