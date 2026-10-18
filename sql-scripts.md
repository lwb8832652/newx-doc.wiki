# SQL 脚本清单

各模块建表脚本的汇总与版本对照。共 **16 个业务模块 501 张表**，字段完整（含 `creator` / `create_time` / `updater` / `update_time` / `deleted` / `tenant_id`），带初始化数据，可直接导入。

## 一、基础框架（必须先装）

| 文件 | 版本 | 表数 | 内容 | 下载 |
| --- | --- | --- | --- | --- |
| `ruoyi-vue-pro.sql` | **v2026.09** · 2026-09-26 | 48 | `system_*` 32 张、`infra_*` 11 张、`yudao_*` 5 张 | [下载](https://lwb8832652.github.io/newx-doc/sql/ruoyi-vue-pro.sql) |
| `quartz.sql` | v2026.09 · 2026-09-26 | 11 | Quartz 定时任务框架 | [下载](https://lwb8832652.github.io/newx-doc/sql/quartz.sql) |

这两份是框架运行的最小集合，业务模块的表都依赖它们。

> **版本说明**：取自官方仓库 release `v2026.09(jdk25)`（2026-09-30 发布），SQL 文件最后一次提交为 `4d99d84`（2026-09-26）。与 MES、FMS 模块的 2026-09-26 版本同期，属于同一批发布。
>
> 想确认是否有更新版本，可以查 [GitHub 最新 release](https://github.com/YunaiV/ruoyi-vue-pro/releases/latest) 的 tag 是否仍为 `v2026.09`。

## 二、业务模块

按表数排序：

| 模块 | 版本 | 表数 | 大小 | 关键表 | 链接 |
| --- | --- | --- | --- | --- | --- |
| MES | 2026-09-26 | 133 | 616 KB | `mes_pro_*`、`mes_wm_*`、`mes_cal_*` | [功能开启](https://lwb8832652.github.io/newx-doc/mes/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/mes.sql) |
| HRM | 2026-08-04 | 50 | 1.1 MB | `hrm_employee`、`hrm_salary_*`、`hrm_performance_*` | [功能开启](https://lwb8832652.github.io/newx-doc/hrm/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/hrm.sql) |
| 商城 | 2026-04-18 | 49 | 1.0 MB | `mall_product_*`、`mall_order_*`、`mall_promotion_*` | [功能开启](https://lwb8832652.github.io/newx-doc/mall/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/mall.sql) |
| OA | 2026-09-18 | 49 | 298 KB | `oa_leave`、`oa_expense`、`oa_attendance_*` | [功能开启](https://lwb8832652.github.io/newx-doc/oa/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/oa.sql) |
| ERP | 2026-04-18 | 33 | 76 KB | `erp_purchase_*`、`erp_sale_*`、`erp_stock_*` | [功能开启](https://lwb8832652.github.io/newx-doc/erp/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/erp.sql) |
| PMS | 2026-09-03 | 33 | 343 KB | `pms_project`、`pms_task`、`pms_kb_*` | [功能开启](https://lwb8832652.github.io/newx-doc/pms/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/pms.sql) |
| FMS | 2026-09-26 | 30 | 917 KB | `fms_account_set`、`fms_voucher_*` | [功能开启](https://lwb8832652.github.io/newx-doc/fms/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/fms.sql) |
| CRM | 2026-09-19 | 21 | 102 KB | `crm_customer`、`crm_business`、`crm_contract` | [功能开启](https://lwb8832652.github.io/newx-doc/crm/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/crm.sql) |
| IM | 2026-06-20 | 17 | 379 KB | `im_conversation`、`im_message`、`im_group` | [功能开启](https://lwb8832652.github.io/newx-doc/im/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/im.sql) |
| IoT | 2026-06-20 | 16 | 115 KB | `iot_device`、`iot_product`、`iot_rule_*` | [功能开启](https://lwb8832652.github.io/newx-doc/iot/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/iot.sql) |
| WMS | 2026-05-15 | 16 | 82 KB | `wms_warehouse`、`wms_inventory`、`wms_order_*` | [功能开启](https://lwb8832652.github.io/newx-doc/wms/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/wms.sql) |
| 支付 | 2026-04-18 | 14 | 655 KB | `pay_app`、`pay_order`、`pay_refund` | [功能开启](https://lwb8832652.github.io/newx-doc/pay/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/pay.sql) |
| AI 大模型 | 2026-04-16 | 13 | 2.1 MB | `ai_model`、`ai_chat_*`、`ai_knowledge_*` | [功能开启](https://lwb8832652.github.io/newx-doc/ai/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/ai.sql) |
| 会员中心 | 2026-05-30 | 11 | 83 KB | `member_user`、`member_level`、`member_point_*` | [功能开启](https://lwb8832652.github.io/newx-doc/member/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/member.sql) |
| 工作流 | 2026-04-18 | 8 | 902 KB | `bpm_definition`、`bpm_task`、`bpm_process_instance` | [功能开启](https://lwb8832652.github.io/newx-doc/bpm) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/bpm.sql) |
| 微信公众号 | 2026-04-18 | 8 | 22 KB | `mp_account`、`mp_material`、`mp_menu` | [功能开启](https://lwb8832652.github.io/newx-doc/mp/build) · [下载 SQL](https://lwb8832652.github.io/newx-doc/sql/mp.sql) |

> 工作流那份 902 KB 里大部分是 Flowable 的流程定义数据（335 条 INSERT），表本身只有 8 张。

## 三、导入顺序

```sql
-- 1. 基础框架
source ruoyi-vue-pro.sql;
source quartz.sql;

-- 2. 业务模块（按需）
source 商城.sql;
source ERP.sql;
```

**工作流建议最后单独导入**。它会往 `act_*` 表写 Flowable 的流程定义和部署记录，和其他模块混在一起执行时出错不好定位。

## 四、注意事项

- **表数差异**：文档正文里描述的表结构，与脚本实际建表数存在差额。原因是脚本包含大量关联表、日志表和初始化数据表，文档只展开了核心表。
- **版本更新**：部分模块的文件名不带日期（如 `wms.sql.zip`），实际是持续覆盖更新的最新版，下载后以脚本内容为准。
- **多租户**：所有业务表都带 `tenant_id` 字段，非多租户场景需要在建表后去掉该字段与对应的索引。
- **密钥已移除**：原始脚本的初始化数据里带有云存储（阿里云 / 腾讯云 / 火山引擎）、短信渠道、AI 平台的真实密钥。这些配置行已替换为 `-- [已移除]` 注释，导入后需要在管理后台重新填写自己的密钥。

## 五、文件位置

```
iocoder_docs/sql/
├── modules/              16 个模块的完整 SQL（501 表）
├── modules-extracted/    文档正文提取版（439 表，精简字段，仅供对照）
├── zsxq/                 原始压缩包
├── ruoyi-vue-pro.sql     基础框架
├── quartz.sql
└── README.md             完整说明
```
