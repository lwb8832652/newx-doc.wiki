# 功能开启

> 原文：https://doc.iocoder.cn/pms/build/

进度说明：

- 管理后台，请使用 <https://gitee.com/yudaocode/yudao-ui-admin-vue3> 仓库的 `master` 分支
- 后端项目，请使用 <https://gitee.com/zhijiantianya/ruoyi-vue-pro> 仓库的 `master`（JDK8）、`master-jdk17`（JDK17/21）或 `master-jdk25`（JDK25）分支

PMS 系统，后端由 `yudao-module-pms` 模块实现，前端由 `yudao-ui-admin-vue3` 的 `pms` 目录实现。

考虑到编译速度，默认 `yudao-module-pms` 模块是关闭的，需要手动开启。步骤如下：

- 第一步，开启 `yudao-module-pms` 模块
- 第二步，导入 PMS 系统的 SQL 数据库脚本
- 第三步，重启后端项目，确认功能是否生效

## 1. 第一步，开启模块

① 修改根目录的 [`pom.xml`](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/pom.xml)  文件，取消 `yudao-module-pms` 模块的注释。如下图所示：

![取消  模块的注释](images/7187b629dd1b.png)

② 修改 `yudao-server` 目录的 [`pom.xml`](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/yudao-server/pom.xml)  文件，引入 `yudao-module-pms` 模块。如下图所示：

![引入  模块](images/a60976e5537d.png)

③ 点击 IDEA 右上角的【Reload All Maven Projects】，刷新 Maven 依赖。如下图所示：

![刷新 Maven 依赖](images/dea0e84bd761.png)

## 2. 第二步，导入 SQL

点击 [`pms.sql.zip`](https://t.zsxq.com/YsrwB)  下载附件，解压出 SQL 文件，然后导入到数据库中。如下图所示：

友情提示：↑↑↑ pms.sql 是可以点击下载的！ ↑↑↑

重要说明：该 SQL 仅芋道星球成员可使用和商用，否则视为侵权（索赔 100 万，永久追溯）【下载即视为同意】。

![导入数据库](images/c7c3039a5370.png)

以 `pms_` 作为前缀的表，就是 PMS 模块当前源码维护的表，一共 **33** 张，按业务模块分为：

| 子前缀 | 模块 | 表数量 |
| --- | --- | --- |
| `pms_project*`、`pms_iteration`、`pms_work_item*` | 项目中心 | 17 |
| `pms_knowledge_*` | 知识中心 | 16 |

## 3. 第三步，重启项目

重启后端项目，然后访问前端的 PMS 菜单，确认功能是否生效。如下图所示：

![确认功能是否生效](images/308d94f82ab4.png)

进入 [PMS 项目管理 -> 项目中心 -> 工作台]，确认工作项和迭代的数量统计、列表可以正常返回；再进入「我的项目」和「知识中心 -> 知识库」，确认项目列表和知识库列表可以正常加载。

至此，我们就成功开启了 PMS 的功能 🙂

## 4. 全局说明

① **回收站清理依赖定时任务**：知识库回收站默认保留 30 天，由 PmsKnowledgeRecycleCleanJob 清理到期记录。请在 [基础设施 -> 定时任务] 中配置该 Job（如果是微服务版本，需要去 XXL-Job 里配置）。未配置时，到期记录会一直保留在回收站中。
