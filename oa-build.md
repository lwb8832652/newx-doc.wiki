# 功能开启

> 原文：https://doc.iocoder.cn/oa/build/

进度说明：

- 管理后台，请使用 <https://gitee.com/yudaocode/yudao-ui-admin-vue3> 仓库的 `master` 分支
- 后端项目，请使用 <https://gitee.com/zhijiantianya/ruoyi-vue-pro> 仓库的 `master`（JDK8）、`master-jdk17`（JDK17/21）或 `master-jdk25`（JDK25）分支

OA 系统，后端由 `yudao-module-oa` 模块实现，前端由 `yudao-ui-admin-vue3` 的 `oa` 目录实现。

考虑到编译速度，默认 `yudao-module-oa` 模块是关闭的，需要手动开启。步骤如下：

- 第一步，开启 `yudao-module-oa` 模块
- 第二步，导入 OA 系统的 SQL 数据库脚本
- 第三步，重启后端项目，确认功能是否生效
- 第四步，初始化 OA 审批流程

补充说明：

由于 OA 的用品领用、用印、会议室预定、用车、公文、出差报销、请假加班等申请使用到 BPM 的审批功能，所以你需要先看 [《工作流》](bpm) 文档，将工作流开启！工作汇报的提交只改变汇报状态，不经过 BPM 审批。

## 1. 第一步，开启模块

① 修改根目录的 [`pom.xml`](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/pom.xml)  文件，取消 `yudao-module-oa` 模块的注释。如下图所示：

![取消  模块的注释](images/42f9be877998.png)

② 修改 `yudao-server` 目录的 [`pom.xml`](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/yudao-server/pom.xml)  文件，引入 `yudao-module-oa` 模块。如下图所示：

![引入  模块](images/2ff2181248ad.png)

③ 点击 IDEA 右上角的【Reload All Maven Projects】，刷新 Maven 依赖。如下图所示：

![刷新 Maven 依赖](images/dea0e84bd761.png)

## 2. 第二步，导入 SQL

点击 [`oa.sql.zip`](https://t.zsxq.com/pgX9C)  下载附件，解压出 SQL 文件，然后导入到数据库中。如下图所示：

友情提示：↑↑↑ oa.sql 是可以点击下载的！ ↑↑↑

重要说明：该 SQL 仅芋道星球成员可使用和商用，否则视为侵权（索赔 100 万，永久追溯）【下载即视为同意】。

![导入数据库](images/332ab4878554.png)

以 `oa_` 作为前缀的表，就是 OA 模块当前源码维护的表，一共 **48** 张，按业务模块分为：

| 子前缀 | 模块 | 表数量 |
| --- | --- | --- |
| `oa_schedule*`、`oa_task*`、`oa_plan`、`oa_work_report` | 工作协作 | 7 |
| `oa_announcement*`、`oa_discussion*`、`oa_vote*`、`oa_contact*`、`oa_note*` | 信息协作 | 13 |
| `oa_mail_*` | 企业邮箱 | 4 |
| `oa_file_*` | 企业云盘 | 3 |
| `oa_supply_*`、`oa_seal*` | 办公用品与用印 | 5 |
| `oa_meeting_room*`、`oa_vehicle*` | 会议室与车辆 | 5 |
| `oa_official_doc_*` | 公文管理 | 3 |
| `oa_travel_*`、`oa_reimbursement` | 出差与报销 | 3 |
| `oa_attendance`、`oa_leave_apply`、`oa_overtime_apply`、`oa_regular_apply`、`oa_resign_apply` | 考勤与人事申请 | 5 |

## 3. 第三步，重启项目

重启后端项目，然后访问前端的 OA 菜单，确认功能是否生效。如下图所示：

![确认功能是否生效](images/678b19c49a2c.png)

如果菜单未显示，检查当前角色是否分配了「OA 办公协同」菜单及对应权限，重新登录后查看。

## 4. 第四步，初始化审批流程

OA 的申请表单由业务模块实现，审批节点、审批人及流程进度由 BPM 提供。

① 在 IDEA 中，打开 `yudao-module-oa/src/test/java/cn/iocoder/yudao/module/oa/service/OaBpmModelInitTest.java`。

② 确认本地后端已启动并开启 mock 登录，按实际环境配置类中的 `BASE_URL`（后端接口地址）、`TENANT_ID`（租户编号）、`USER_ID`（用户编号）和 `TOKEN`（mock 登录令牌）。

③ 在 IDEA 中执行对应业务的初始化测试方法。测试会读取流程文件，设置流程管理人为 `USER_ID`，导入并发布流程；已存在的模型不会覆盖，尚未发布时补充发布，已发布时不重复创建流程版本。

④ 进入 [工作流程 -> 流程管理 -> 流程模型] 菜单，检查流程管理人、发起权限、审批人和业务表单配置，确认流程已发布。**仅导入模型但未发布时，业务申请不能正常提交。**

| 业务 | 流程标识 |
| --- | --- |
| 用品领用 | `oa_supply_apply` |
| 用印申请 | `oa_seal_apply` |
| 会议室预定 | `oa_meeting_room_booking` |
| 用车、还车 | `oa_vehicle_apply`、`oa_vehicle_return` |
| 公文发文、收文 | `oa_official_doc_send`、`oa_official_doc_receive` |
| 出差、差旅报销 | `oa_travel_apply`、`oa_travel_reimbursement` |
| 普通费用报销 | `oa_reimbursement` |
| 请假、加班 | `oa_leave_apply`、`oa_overtime_apply` |
| 转正、离职 | `oa_regular_apply`、`oa_resign_apply` |

至此，我们就成功开启了 OA 的功能 🙂
