# 移动端会员管理

> 原文：https://doc.iocoder.cn/member/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的会员中心，重点说清楚两件事：会员模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-member` 模块与 `/member/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 会员管理：会员用户、会员标签、会员等级、会员分组。
- 积分与签到：会员积分、签到配置、签到记录。
- 其它配置：会员配置，以及会员详情中的相关业务记录。

![会员中心移动端](images/bdef9bef8e89.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「会员中心」即可进入。

## 3. 代码位置

- 页面：`src/pages-member/`
- 接口：`src/api/member/`
