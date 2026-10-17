# 移动端 AI 大模型

> 原文：https://doc.iocoder.cn/ai/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 AI 大模型，重点说清楚两件事：AI 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-ai` 模块与 `/ai/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- AI 创作：对话、绘图、写作、音乐、思维导图。
- AI 应用：知识库、工作流。
- 控制台：模型、API 密钥、聊天角色、工具，以及各类创作记录管理。

![AI 大模型移动端](images/a69d4a9e9fca.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「AI 大模型」即可进入。

## 3. 代码位置

- 页面：`src/pages-ai/`
- 接口：`src/api/ai/`
