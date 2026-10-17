# 移动端公众号管理

> 原文：https://doc.iocoder.cn/mp/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的公众号管理，重点说清楚两件事：公众号模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-mp` 模块与 `/mp/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 账号与粉丝：公众号账号、标签、粉丝管理。
- 互动管理：菜单、自动回复、消息、消息模板。
- 素材与统计：素材、图文草稿、发表记录、数据统计。

![公众号管理移动端](images/04fab41001ad.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「MP 公众号」即可进入。

## 3. 代码位置

- 页面：`src/pages-mp/`、`src/pages-statistics/mp/`
- 接口：`src/api/mp/`
