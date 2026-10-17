# 移动端 IoT 物联网

> 原文：https://doc.iocoder.cn/iot/mobile/

友情提示

本文讲解 yudao 移动端（uni-app 版）的 IoT 物联网，重点说清楚两件事：IoT 模块**已经提供手机端**、当前支持的**主要功能**。

- 仓库：<https://github.com/yudaocode/yudao-ui-admin-uniapp>，基于 `uni-app` + `Vue3` + `wot-ui` 实现，支持 H5、微信小程序等多端。
- 后端：复用 PC 端同一套 `yudao-module-iot` 模块与 `/iot/**` 接口，移动端只是换了一层 UI。

## 1. 移动端功能

- 设备接入：产品、设备、产品分类、设备分组、产品物模型。
- 规则引擎：场景联动、数据流转。
- 告警与运维：告警配置、告警记录、OTA 固件，以及 IoT 首页统计。

![IoT 移动端](images/697b10d03a8f.png)

## 2. 启动与发布

- 启动：参考 [《快速启动【前端】》](quick-start-front) 文档的「1.4 Vue3 + uni-app 版本」小节。
- 发布：参考 [《运行发布》](admin-uniapp-deploy) 文档。

启动完成后，在工作台选择「IoT 物联网」即可进入。

## 3. 代码位置

- 页面：`src/pages-iot/`、`src/pages-statistics/iot/`
- 接口：`src/api/iot/`
