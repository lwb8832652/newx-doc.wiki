# 公众号统计

> 原文：https://doc.iocoder.cn/mp/statistics/

本章节，讲解公众号统计的相关内容，包括用户、消息、接口分析。对应 [公众号管理 -> 数据统计] 菜单，如下图所示：

![界面](images/7811866717b3.png)

## 1. 表结构

暂无，全部基于微信公众号提供的 API 接口。

- 用户增减数据 + 累计用户数据：[《微信公众号官方文档 —— 用户分析》](https://developers.weixin.qq.com/doc/offiaccount/Analytics/User_Analysis_Data_Interface.html)
- 消息概况数据：[《微信公众号官方文档 —— 消息分析》](https://developers.weixin.qq.com/doc/offiaccount/Analytics/Message_analysis_data_interface.html)
- 接口分析数据：[《微信公众号官方文档 —— 接口分析》](https://developers.weixin.qq.com/doc/offiaccount/Analytics/Analytics_API.html)

## 2. 数据统计界面

- 前端：[/@views/mp/statistics](https://github.com/yudaocode/yudao-ui-admin-vue2/blob/master/src/views/mp/statistics/index.vue)
- 后端：[MpStatisticsController](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/yudao-module-mp/src/main/java/cn/iocoder/yudao/module/mp/controller/admin/statistics/MpStatisticsController.java)
