# 移动端 IM 即时通讯

> 原文：https://doc.iocoder.cn/im/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 IM 即时通讯，重点说清楚两件事：IM 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-im` 模块与 `/im/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 聊天：会话列表、私聊、群聊、频道消息，以及图片、文件、语音等消息类型。
- 通讯录：好友、好友申请、群组和群成员管理。
- 运营管理：消息查询、频道、通话记录、敏感词、系统表情和数据统计。

![IM 即时通讯移动端](images/9ed09380d22b.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「IM 即时通讯」即可进入。

## 3. 代码位置

- 页面：`src/pages-im/`、`src/pages-statistics/im/`
- 接口：`src/api/im/`
