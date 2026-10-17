# 【v2026-09】

> 原文：https://doc.iocoder.cn/changelog/2026-09/

## 新增 OA 协同办公、PMS 项目管理，支持独立手机端操作

本月概要：

- 【OA】完成 OA 协同办公模块整合，补齐对应的后端工程与业务能力，并支持 Admin 移动端。
- 【PMS】完成项目管理模块整合，补齐对应的后端工程与业务能力，并支持 Admin 移动端。
- 【稳定性】修复工作流、AI、IoT、CRM、ERP、FMS、IM 及前端管理后台等模块的用户反馈问题，增强系统稳定性。

### 📈 Statistic

- 总代码行数：647011
- 源码代码行数：416656
- 注释行数：135879
- 单元测试用例数：4285

### 🚀 新增功能

后端框架专区：

- 【新增】增加 OceanBase MySQL 模式的接入支持，提供 Docker 测试环境、初始化 SQL 及 SQL 同步生成入口；验证基础 JDBC 操作与 Flowable 引擎的建表、部署、审批等流程，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [00680ddc1b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/00680ddc1b5ab9c035b2c0392378388d96112e1d) ，对应国产数据库适配诉求 [IK3MDW](https://gitee.com/zhijiantianya/yudao-cloud/issues/IK3MDW) ，使用方式见 [《国产信创数据库》](xinchuang-db)
- 【新增】增加文件上传类型白名单校验，后端上传根据文件内容识别类型，前端直传校验文件名类型，支持 SVG 等常用图片、文档、压缩包和音视频，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [03ce4fad57](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/03ce4fad5766bd85d318b9d6fb4cf8e43dad92d1) ，对应 [#270](https://gitee.com/zhijiantianya/yudao-cloud/pulls/270)
- 【新增】增加超级管理员、租户管理员账号保护，禁止禁用及单个、批量删除管理员账号，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [223a4d816](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/223a4d816aa1c198dbc3b8e252700e183ee709a1) ，对应 <https://t.zsxq.com/MbI7r>

OA 协同办公专区：

- 【新增】日常协作：支持日程、任务、工作计划、工作汇报、公告、讨论、通讯录和笔记，覆盖参与人共享、任务反馈、公告阅读、讨论互动及内容分享；由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [单体后端 09cf3017e1](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/09cf3017e19fcf8dd17ee0993f2cc989f27a9fd9) 、[Vue3 b2c0d339d](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/b2c0d339d)
- 【新增】办公服务：支持企业邮箱和企业云盘，提供企业服务、个人账号、文件夹、邮件、目录、共享权限及收藏等功能；同步 Vue3、Vben5.0 和 UniApp 管理后台
- 【新增】行政管理：支持办公用品、用印、会议室和车辆管理，覆盖用品领用发放与归还、印章申请、会议室预定、用车和还车申请
- 【新增】流程申请：支持公文、出差、费用报销、请假、加班、转正和离职申请，支持保存草稿后提交 BPM 审批，并按业务类型关联出差、用品、会议室和车辆等后续操作；同时支持 UniApp 移动端 OA，覆盖 H5、微信小程序等多端，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [3e28510ce](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/3e28510ce)

PMS 项目管理专区：

- 【新增】项目中心：支持项目、成员、分组、收藏、公告、模板、迭代、工作项、状态、看板、标签、评论、动态和工时，覆盖项目从创建、规划到执行的协作流程；由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [单体后端 31aded61d8](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/31aded61d8) 、[Vue3 2e0019924](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/2e0019924)
- 【新增】知识中心：支持知识库、文件夹、文档、模板、文档权限与协作，覆盖文档创建、共享、收藏、回收站和最近使用等场景，并支持 UniApp 移动端；由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [Vben5.0 0c2b873af](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0c2b873af) 、[UniApp 510e7c94a](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/510e7c94a)

商城系统专区：

- 【新增】订单分佣的一级推广人改为使用订单记录的推广人，支持按订单确定佣金归属；二级推广人仍从一级推广人的绑定关系获取，由 [@wuKongD](https://gitee.com/wuKongD)  贡献 [#268](https://gitee.com/zhijiantianya/yudao-cloud/pulls/268)
- 【新增】商品 SKU 的销售价、市场价、成本价及一二级分销佣金增加后端下限校验，五个金额字段均使用 `@Min(0)` 拒绝负数入参，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1235](https://github.com/YunaiV/ruoyi-vue-pro/pull/1235)
- 【新增】多规格商品创建时增加 SKU 属性组合非空校验，属性为空时返回明确的业务错误，避免生成非法的 `IN ()` SQL 导致接口报 500，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1234](https://github.com/YunaiV/ruoyi-vue-pro/pull/1234)

ERP 进销存专区：

- 【新增】采购入库单明细增加 `@Valid` 级联校验，产品数量增加必须大于 0 的接口校验，阻止 0 和负数量写入，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1233](https://github.com/YunaiV/ruoyi-vue-pro/pull/1233)
- 【新增】产品删除增加采购订单、入库单、退货单及销售订单、出库单、退货单六类单据的引用校验，禁止删除已被业务单据引用的产品，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1242](https://github.com/YunaiV/ruoyi-vue-pro/pull/1242)

MES 制造执行专区：

- 【优化】补充单白班未配置倒班方式、倒班天数时的排班回归测试，验证跨两天每天生成一条正确的班组、班次记录，由 [@芋道源码](https://gitee.com/zhijiantianya)  补充 [66780d9b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/66780d9b1a009eba803ceff62b47a408f8b51b7b) ，对应 <https://wx.zsxq.com/dweb2/index/topic_detail/22258258458254141>

CRM 客户管理专区：

- 【新增】产品删除增加合同、商机引用校验，禁止删除已被业务单据引用的产品，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1242](https://github.com/YunaiV/ruoyi-vue-pro/pull/1242)
- 【优化】统一产品 DO、请求与响应 VO，以及商机、合同明细中的产品单位字段类型，均使用 Java 原始类型 `int`，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [00798fed](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/00798feda7542269bd77ab27850ac8d99b35c983) ，对应 [#1206](https://github.com/YunaiV/ruoyi-vue-pro/issues/1206)
- 【新增】合同金额增加服务端非负校验，使用 `@DecimalMin(0)` 拒绝负金额入参，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1241](https://github.com/YunaiV/ruoyi-vue-pro/pull/1241)

工作流专区：

- 【新增】管理端发起动态表单流程增加服务端必填字段校验，根据表单定义检查必填项，缺失时拒绝创建流程实例，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1245](https://github.com/YunaiV/ruoyi-vue-pro/pull/1245)

FMS 财务管理专区：

- 【优化】完善新增、修改及导入科目的账套初始化前置校验，财务参数缺失时返回明确的业务提示，避免空指针异常，由 [@dadiyang](https://github.com/dadiyang)  提交 [#1213](https://github.com/YunaiV/ruoyi-vue-pro/pull/1213) ，[@芋道源码](https://gitee.com/zhijiantianya)  完善 [b0397843](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/b0397843a801e61693139bcba48fcec0910e4e99)

Vue3、Vben5.0 管理后台专区：

- 【优化】优化 Vben5.0 的 web-antd、web-antdv-next、web-ele 表格工具栏状态变化时的重复渲染；公共表格组件避免在计算配置时执行插槽，并移除 `TableAction` 无效的深度监听，由 [@芋道源码](https://gitee.com/zhijiantianya)  贡献 [0d86100e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0d86100e5827b908e649b7102df49a89423b5e89) ，对应 [星球反馈](https://wx.zsxq.com/group/88858522214142/topic/45544211885114158)

UniApp 管理后台专区：

- 【新增】工作台菜单、大分组和二级分组支持通过 `menu.json` 的 `visible` 配置显示或隐藏，默认显示；子菜单全部隐藏或无权限时自动隐藏空分组，搜索、常用及最近使用入口同步过滤，由 [@芋道源码](https://gitee.com/zhijiantianya)  完善 [5b6e1dafb](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/5b6e1dafb3a8ba97adac369d7221d149bb4bf626) ，对应 <https://t.zsxq.com/n9tvN>
- 【优化】优化 UniApp 商城主包体积，新增按需导出的 lodash 工具入口，统一页面、组件及 store 的方法引入，避免从 `lodash-es` 根入口加载完整函数集合，减少主包冗余代码

### 🐞 问题修复

后端框架专区：

- 【修复】修复 Excel 导入模板在下拉字典或选项为空时生成非法引用范围，以及地区字段缺少写出转换、导致模板下载失败的问题；空选项列跳过下拉校验，并将地区编号写为完整路径，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1217](https://github.com/YunaiV/ruoyi-vue-pro/pull/1217)
- 【修复】修复 Spring Boot 4.x 单体版 `local` 环境禁用 Quartz 自动配置时，`QuartzAutoConfiguration` 仍使用旧包名的问题，更新为 `org.springframework.boot.quartz.autoconfigure.QuartzAutoConfiguration`，由 [@xlt](https://gitee.com/xlto)  贡献 [!1597](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1597)
- 【修复】修复启用积木报表后，旧版 `swagger-annotations-jakarta` 依赖冲突导致 API 文档报错、无法显示的问题，从积木报表依赖中排除该传递依赖，由 [@Crab](https://gitee.com/craa)  提交 [!1594](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1594) ，[@芋道源码](https://gitee.com/zhijiantianya)  简化修复 [4f312677](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/4f3126771ead785c042674c0b08fa87bcd8768e3)
- 【修复】修复 AI 与积木报表模块同时引入时，多个 `ChatModel` Bean 导致 `ChatClient.Builder` 自动配置报错、后端启动失败的问题；按项目版本对齐 Spring AI BOM 并关闭该自动配置，同时调整 Spring Boot 4 微服务版的 Redis、DashScope 自动配置，由 [@fanweibin2018](https://gitee.com/fanweibin2018)  提交 [!1591](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1591) ，[@芋道源码](https://gitee.com/zhijiantianya)  完善 [单体版 b0fc5856](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/b0fc5856fba3805f0ea52fc2865dcd4aa29ec897) 、[微服务版 6655bdc9](https://gitee.com/zhijiantianya/yudao-cloud/commit/6655bdc99eeeda24c0b172f6c75bf45ea71cd6f8)
- 【修复】修复异步任务使用 JDK 动态代理时，IM 服务按实现类获取自身 Bean 抛出 `NoSuchBeanDefinitionException`，导致好友申请、私聊发送等写操作报 500 的问题；为 `@EnableAsync` 显式设置 `proxyTargetClass = true`，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1223](https://github.com/YunaiV/ruoyi-vue-pro/pull/1223)
- 【修复】修复 JDK8 微服务版使用 WxJava 的 HttpComponents 5 实现时，System 服务未引入 `httpclient5`，导致微信服务初始化报 `NoClassDefFoundError` 的问题；显式添加依赖，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [654415c09](https://gitee.com/zhijiantianya/yudao-cloud/commit/654415c096dfb34feb6ca86c15df790c2903257b) ，对应 [IKF0TD](https://gitee.com/yudaocode/yudao-cloud-mini/issues/IKF0TD) 、[IKDB00](https://gitee.com/zhijiantianya/yudao-cloud/issues/IKDB00#note_51107397)

AI 大模型专区：

- 【修复】修复 UniApp 管理后台在微信小程序中使用 AI 聊天、写作、思维导图时，因缺少 `AbortController` 导致流式生成报错的问题；在 SSE 模块局部兼容控制器，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [9688c2cbf](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/9688c2cbf116194ffb38c723ffc8be64a1c61597) ，对应 <https://t.zsxq.com/4wULf>
- 【修复】修复 AI 工作流主键序列名误写为 `ai_workflow`，导致使用数据库序列生成主键时无法匹配 `ai_workflow_seq` 的问题，由 [@codelearner1024](https://gitee.com/weigang_wu)  贡献 [#271](https://gitee.com/zhijiantianya/yudao-cloud/pulls/271)

IoT 物联网专区：

- 【修复】修复 JDK8 单体版、微服务版 IoT 网关因 Kotlin、Okio 依赖版本不兼容，导致启动失败或 RPC 请求报错的问题；仅在网关模块显式引入兼容版本，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [单体版 42f27923c8](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/42f27923c89962e286ff96c920ed2ed22351df2f) 、[微服务版 a2f239c61](https://gitee.com/zhijiantianya/yudao-cloud/commit/a2f239c61ac6911559a20f9d6932d970dacb1f9b) ，对应 <https://t.zsxq.com/Jn7rM>
- 【修复】修复 UniApp 管理后台场景联动的触发器、附加条件选择“在…之间”“不在…之间”时只有一个比较值输入框的问题；补齐范围起点、终点输入及编辑回显，切换操作符时清空旧值，并校验两个边界均已填写，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [06cf302ad](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/06cf302ad45955dbf5711a779386a20ab4206c18) ，对应 <https://t.zsxq.com/8Vxvo>
- 【修复】修复 Vben5.0 的 Antd、Antdv Next、Element Plus 三套前端在产品详情中物模型列表高度收缩的问题；移除 Tab 子视图内嵌套的 Page 自动高度及表格自动高度配置，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [b710041e6](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b710041e622e091d9ff496d291fda4eb8783141d)
- 【修复】修复物模型单位“无”因字典值为空而无法选择的问题，将 MySQL 初始化脚本中的字典值改为 `-`，由 [@iamdzk](https://gitee.com/iamdzk)  贡献 [!1595](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1595)
- 【修复】修复 Vue3、Vue2 管理后台 IoT 设备列表部署后默认图片和图标无法显示的问题，将 PNG、SVG 改为资源导入，并补齐 Vue2 缺失的 SVG，由 [@iamdzk](https://gitee.com/iamdzk)  提交 [!908](https://gitee.com/yudaocode/yudao-ui-admin-vue3/pulls/908) ，同步修复 Vue2

PMS 项目管理专区：

- 【修复】修复 Vue3 及 Vben5.0 的 Antd、Antdv Next、Element Plus 前端在 PMS 项目协作配置中新增看板列后，保存状态设置提示“工作项状态排序数据无效”的问题；提交时不传递临时看板编号，并补齐 Vue3 的“事项类型、适用项目”显示，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 6e5b41d3d](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/6e5b41d3ddd061790aa6c24f290895b609e7c0c0) 、[Vben5.0 cc6714c96](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/cc6714c9682bf5d9ac124395094b2094d16823e2) ，对应 <https://t.zsxq.com/EyxMK>
- 【修复】修复 UniApp 管理后台知识库协作权限页面的字典方法导入错误，导致类型检查及 H5、微信小程序构建失败的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [9688c2cbf](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/9688c2cbf116194ffb38c723ffc8be64a1c61597)
- 【修复】修复 Vben5.0 的 Antd、Antdv Next、Element Plus 三套前端因事项选择组件导入缺失或路径错误，导致 PMS 工作台加载失败、事项详情组件解析异常的问题；补齐导入并统一指向现有组件，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [a1c25e503](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a1c25e503db90c722b80d3700a47ceae5d9cf07e)
- 【修复】修复 Vben5.0 的 Antd、Antdv Next、Element Plus 三套前端“我的项目”切换页面后个人分组选项丢失、导致页面报错及重复警告的问题；同时修复 Vue3 及上述三套前端“项目设置”“退出项目”菜单权限判断不生效的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 09d5058c3](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/09d5058c376564bf80e6fc6c07941507c44354be) 、[Vue3 5967263ca](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/5967263ca9b6331e0c92529cff81366e1360ca9e)

HRM 人力资源专区：

- 【修复】修复工资表在分类下没有可见明细时仍显示空分类列，以及 UniApp 员工工资详情展示已隐藏薪资项的问题；同步六套后端与 Vue3、Vben5.0、UniApp 管理后台，修复 Vben 月度工资表首次打开的初始化报错，并完善标准薪资项同步提示、恢复入口说明和表头生效时机文档，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 cb160583b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/cb160583b456b6a78493af4b184fe694c09d01ef) 、[Vue3 08cd0f20e](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/08cd0f20e158e7baf5a851fc3bf561e4d25873bb) 、[Vben5.0 7034b293d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/7034b293dbed87720024c5e19e7ffe20213ca0ef) 、[UniApp 319774b7e](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/319774b7e5fbdac8a3d92514de82dfd473f97c5e) ，对应 <https://t.zsxq.com/WRIEJ>
- 【修复】修复 HRM 定薪、调薪误带出加班工资、考勤扣款及已停用工资项的问题；统一 Vue3、Vben5.0、UniApp 管理后台与后端保存、导入的可定调薪项范围，修复默认模板加载及表格初始化异常，并同步薪资配置文档，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 25f030ddc](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/25f030ddcfdec420bd97eb2b4ce0e215f8021c6b) 、[Vue3 1cad50061](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/1cad500614657b1a8369af272218893689786224) 、[Vben5.0 c5d61631e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/c5d61631e2a577b596ec98f099eb333b88cf4fea) 、[UniApp 80c6f259c](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/80c6f259c37de836417fd983118984f06bd1f9f8) ，对应 <https://t.zsxq.com/hhClm>
- 【修复】修复 Vue3、Vben5.0 的 Antd、Antdv Next、Element Plus 及 UniApp 管理后台从 HR 工作台进入员工列表时，默认全职条件导致本月入职人员遗漏、页签人数与筛选结果不一致的问题；增加“本月入职”页签，切换状态、重置时清除来源条件，并修复移动端页签错选及 PC 刷新、缓存重进后的筛选同步，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 a51ff3cde](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/a51ff3cdeefa095bbe4366209238a56e99448257) 、[Vben5.0 2612679da](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/2612679da4e4851ab85fb5212a3a676ac1f8487a) 、[UniApp feba3731a](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/feba3731a29b643b88935a0944fb974f15423c12) ，对应 <https://t.zsxq.com/KkNKW>
- 【修复】修复 Vben5.0 的 Antd、Antdv Next、Element Plus 及 UniApp 管理后台 HRM 员工信息中“岗位”“职位名称”文案不一致的问题；统一表单、详情、提示语及异动记录为“岗位”“岗位职级”，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 59edd3f7f](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/59edd3f7f369fc7ae2fe240a0e85a9d5a507b743) 、[UniApp b17af7f93](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/b17af7f93030a38e47ea7f8543bd00faebad7069) ，对应 <https://t.zsxq.com/C0Jxd>
- 【修复】补齐 MySQL 初始化脚本中的 `hrm_employee_id_type` 证件类型字典及 5 项数据，解决员工档案导入模板下载失败的问题，对应 <https://t.zsxq.com/9p34Y>
- 【修复】修复候选人转员工时，服务端回填的招聘渠道 `channelId` 被隐藏字段校验拒绝、导致无法建档的问题；在携带 `candidateId` 的创建请求中放行该字段，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1211](https://github.com/YunaiV/ruoyi-vue-pro/pull/1211)

MES 制造执行专区：

- 【修复】修复车间、工作站编码唯一索引缺少租户维度，导致不同租户使用相同编码时新增失败的问题；将 `uk_code` 调整为 `(tenant_id, code)` 联合唯一索引，并同步六套后端升级 SQL，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复，对应 <https://t.zsxq.com/M0u0t>
- 【修复】修复采购入库上架明细未继承入库单行批次，导致批次管理物料执行入库时提示批次号不能为空的问题；保存明细时从入库单行补齐批次并校验单据、物料及批次归属，同步六套后端项目，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [单体版 053a100f](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/053a100f5facee21ea30cb57763fe29f14e2f083) 、[微服务版 484224c9](https://gitee.com/zhijiantianya/yudao-cloud/commit/484224c9f4b6e71d88d4c6db40bbf486c4f6154b) ，对应 <https://wx.zsxq.com/dweb2/index/topic_detail/55521151224428114>

FMS 财务管理专区：

- 【修复】修复资产负债表、现金流量表校验及结账时，报表校验与结账概况循环调用导致栈溢出的问题；逐月检查损益结转状态时直接查询损益余额，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1215](https://github.com/YunaiV/ruoyi-vue-pro/pull/1215)
- 【修复】补全 MySQL 资产负债表、利润表、现金流量表及辅助数据模板，修正备抵科目未扣减、营业利润漏计投资收益及筹资现金净额漏减还本金额的问题，对应 [#1213](https://github.com/YunaiV/ruoyi-vue-pro/pull/1213)

商城系统专区：

- 【修复】补齐商城订单、售后、佣金、会员、钱包、访问量及商品统计查询中的租户条件，覆盖关联子查询和 JOIN 两侧，避免缺少实体元数据时统计混入其他租户数据，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [b572669c16](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/b572669c16e67cf7b617c90e85a42e39a4dd4861) ，对应 <https://t.zsxq.com/tpXwb>
- 【修复】修复编辑商品一级分类时，可将“上级分类”设为自身，导致分类从分类树中消失的问题；保存时拒绝父分类为自身的设置，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1229](https://github.com/YunaiV/ruoyi-vue-pro/pull/1229)

CRM 客户管理专区：

- 【修复】修复 Vue3 管理后台 CRM 回款计划列表中“实际回款金额”列标题重复的问题，将剩余金额列更正为“未回款金额”，并移除错误的字段绑定，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [ab7fa43f9](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/ab7fa43f9435d4b8eb8c3e867ceaec19feec732e) ，对应 <https://t.zsxq.com/PBOLD>
- 【修复】修复无产品明细的合同金额被重算覆盖为 0 的问题，无明细时保留传入的合同金额，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1241](https://github.com/YunaiV/ruoyi-vue-pro/pull/1241)
- 【修复】修复公海超期客户自动掉落任务因无登录用户仍触发数据权限校验，产生 `Null key` 异常并回滚、导致客户无法掉入公海的问题；无登录用户的系统调用跳过该校验，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1221](https://github.com/YunaiV/ruoyi-vue-pro/pull/1221)
- 【修复】修复新增回款计划时，查询合同最大期次使用联表 Wrapper 导致 SQL 引用不存在的 `t.contract_id`、创建失败的问题，改用单表查询 Wrapper，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1219](https://github.com/YunaiV/ruoyi-vue-pro/pull/1219)
- 【修复】修复回款、回款计划操作日志的合同名在上下文变量绑定前解析，以及更新回款模板变量名不匹配导致操作日志缺失的问题；将合同名解析改为后置，并将更新模板变量对齐为 `#oldReceivable`，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1247](https://github.com/YunaiV/ruoyi-vue-pro/pull/1247)

ERP 进销存专区：

- 【修复】修复历史 0 数量单据触发库存更新时生成缺少 `SET` 的 SQL 报错的问题，库存增量为 0 时跳过更新，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1233](https://github.com/YunaiV/ruoyi-vue-pro/pull/1233)
- 【修复】修复采购入库单反审批后，采购订单入库进度未回退的问题；`inCount` 仅统计已审核入库单，并在审批、反审批后重算，超订单数量校验仍统计全部入库单（含未审核），由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1243](https://github.com/YunaiV/ruoyi-vue-pro/pull/1243)

IM 即时通讯专区：

- 【修复】修复关闭多租户后，敏感词检测因缺少租户编号而报错的问题；关闭时使用统一词库缓存，并兼容缓存刷新及增删改后的失效，开启时保留租户隔离，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [459986bfca](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/459986bfca82fe006c7d111f43bcfaa6c5891d4e) ，对应 <https://t.zsxq.com/9wGzr>

OA 协同办公专区：

- 【修复】修复 OA 邮箱服务配置未校验服务器主机名或 IP 的问题；拒绝带协议、路径或端口的错误输入，并同步后端、Vue3、Vben5.0 和 UniApp 表单校验，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [单体后端 20f06c5116](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/20f06c5116f38051f5378d1ee8cc7f7a4f85ff2e) 、[微服务后端 6e41a279c](https://gitee.com/zhijiantianya/yudao-cloud/commit/6e41a279c) 、[Vue3 084a3dd66](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/084a3dd66) 、[Vben5.0 4954cdb6e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/4954cdb6e) 、[UniApp a17538650](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/a17538650) ，对应 <https://t.zsxq.com/y1ggF>
- 【修复】修复 OA 请假等动态表单流程可绕过必填校验、空数据也能发起并在审批时失败的问题；创建流程实例前按表单定义校验必填字段，阻止脏流程写入，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1245](https://github.com/YunaiV/ruoyi-vue-pro/pull/1245) ，对应 [3d78d8df95](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/3d78d8df958563f4215411e51dceb50717f5c395)
- 【修复】修复 OA 报销明细编辑、办公用品选择初始化、日程列表和车辆申请选择等前端问题，统一 Vue3、Vben5.0 和 UniApp 的数据回填与表单交互，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 084a3dd66](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/084a3dd66) 、[Vben5.0 4954cdb6e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/4954cdb6e) 、[UniApp a17538650](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/a17538650)

Vue3、Vben5.0 管理后台专区：

- 【修复】修复 Vue3 管理后台图片、文件上传时，旧上传队列残留影响切换表单后的上传结果，以及同名附件删除错项的问题；按文件唯一编号处理上传成功和删除，保留并发上传中的文件，并忽略已移除文件的迟到回调，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [433550753](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/433550753cefc57dadfa062706139bbc3c00af37) ，对应 <https://t.zsxq.com/ijJIP>
- 【修复】修复 Vue3 及 Vben5.0 的 Antd、Antdv Next、Element Plus 前端附件中文文件名显示为 URL 编码的问题；回填时提取并安全解码文件名，去除查询参数，保留原始访问地址，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 7adc78849](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/7adc78849bf44aa52d2b1d5836f66f3211f16955) 、[Vben5.0 4eacb45e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/4eacb45e58533cedf0de31a40bb6ff453452655f) ，对应 <https://t.zsxq.com/B2DLB>
- 【修复】修复 Vben5.0 的 Antd、Antdv Next 前端租户套餐菜单权限、角色菜单权限及部门权限树无法正确选择或编辑回显的问题；显式对齐树组件的表单绑定属性，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [5fcc52827](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/5fcc52827fa26c30307385b50cc8e459d570b6c2) ，对应 [IKDO66](https://gitee.com/yudaocode/yudao-ui-admin-vben/issues/IKDO66)
- 【修复】修复 Vben5.0 的 Antd、Antdv Next 前端公共下拉选择组件与表单绑定不一致，导致 AI 角色模型、知识库、工具选择无法正确保存或回显，以及 MES 上级分类、生产报工审核人已选择仍提示必填的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [910c81b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/910c81b3828d4c540db7906933d4d90be7da929c) ，对应 [IKDO66](https://gitee.com/yudaocode/yudao-ui-admin-vben/issues/IKDO66) 、[IKI622](https://gitee.com/yudaocode/yudao-ui-admin-vben/issues/IKI622)
- 【修复】修复 Vue3 部门新增、修改时，受限用户的上级部门选项仍显示“顶级部门”的问题；仅在部门列表为空或包含顶层部门时显示该选项，并同步 Vue2、Vben5.0、UniApp 管理后台，由 [@张三](https://gitee.com/z-sq)  贡献 [!901](https://gitee.com/yudaocode/yudao-ui-admin-vue3/pulls/901)
- 【修复】修复 Vue3 的 WebSocket 页面连接状态标签颜色显示不正确的问题；将标签的 `color` 属性改为 `type`，连接和断开时分别显示 `success`、`danger` 状态，由 [@Layouwen](https://github.com/Layouwen)  贡献 [#239](https://github.com/yudaocode/yudao-ui-admin-vue3/pull/239)
- 【修复】平台管理员访问租户后刷新时，权限初始化请求错误携带 `visit-tenant-id`，导致无法按登录主体原始租户加载权限、页面卡在启动状态的问题；Vue3 + Element Plus 与 Vben5.0 五端均明确关闭该请求的访问租户上下文，普通租户业务请求保持不变，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 ef200e958](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/ef200e958f13c42b4b7fc502feb46c6db7658555) 、[Vben5.0 a885fe1c9](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a885fe1c937af3f7dce7bfed72313941f71b19a7) ，对应 [#237](https://github.com/yudaocode/yudao-ui-admin-vue3/issues/237)

### 🔨 Dependency Upgrades

- 【升级】Netty BOM 4.2.17.Final → 4.2.18.Final
- 【升级】TDengine JDBC 3.9.0 → 3.9.2
- 【升级】OpenTelemetry API、SDK、OTLP Exporter 1.65.0 → 1.66.0
- 【升级】SkyWalking Logback Toolkit 9.6.0 → 9.7.0
- 【升级】jedis-mock 1.1.18 → 1.1.19
- 【升级】Lombok 1.18.46 → 1.18.48
- 【升级】MapStruct 1.6.3 → 1.7.0.Beta2
- 【升级】fastjson、fastjson2 2.0.64 → 2.0.65
- 【升级】j2mod 3.3.0 → 3.4.0
- 【升级】AWS SDK S3 2.54.7 → 2.55.5
- 【升级】支付宝 SDK 4.40.978.ALL → 4.40.1014.ALL
- 【升级】微信 Java SDK 4.8.6-20260825.155844 → 4.8.6-20260919.232150
- 【升级】JimuReport / JimuBI：Spring Boot 3、4 从 2.5.1 / 2.5.0 升级到 2.5.4 / 2.5.4；Spring Boot 2 保持 2.3.4 / 2.3.2，避免升级 JimuReport 后因缺少 `JimuAiConfigBean` 导致报表服务启动失败
