# 【v2026-10】

> 原文：https://doc.iocoder.cn/changelog/2026-10/

## 

本月概要：

### 📈 Statistic

- 总代码行数：510219
- 源码代码行数：474279
- 注释行数：13801
- 单元测试用例数：0

### 🚀 新增功能

后端框架专区：

- 【新增】增加东方通 TongRDS、TongWeb、TongHttpServer 的兼容与部署说明，由 [@芋道源码](https://gitee.com/zhijiantianya)  提供文档，详见 [《国产信创数据库》](xinchuang-db#_6-东方通-tongrds-缓存) 、[《东方通服务器部署》](deployment-tong)

Vue2 管理后台专区：

- 【对齐】Vue2 + Element UI 管理后台对齐 Vue3 + Element Plus 版全部功能，覆盖 AI、BPM、CRM、ERP、FMS、HRM、IM、Infra、IoT、Mall、Member、MES、MP、OA、Pay、PMS、Report、System、WMS 共 19 个业务模块

### 🐞 问题修复

后端框架专区：

- 【修复】修复 Excel 导出中文表头列宽不足导致换行的问题；按 UTF-8 计算内容宽度并预留显示余量，保留最大列宽限制，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 54b3b58626](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/54b3b5862690c6c2fcde104e8636c758824a93d3) ，对应 <https://t.zsxq.com/Ogn3o>
- 【修复】修复翻译自动配置加载顺序导致 `TranslateUtils` 未初始化，CRM 产品等导出时抛出空指针的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [43b38dfc5b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/43b38dfc5b50df7024a21a2037b8c9db4c44fd70) ，对应 <https://t.zsxq.com/pzkGH>
- 【修复】修复全局 LocalDateTime 反序列化将日期字符串误解析为时间戳的问题，兼容日期、日期时间及 ISO 格式，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1251](https://github.com/YunaiV/ruoyi-vue-pro/pull/1251) ，对应 [#1250](https://github.com/YunaiV/ruoyi-vue-pro/issues/1250)
- 【修复】修复 Docker 运行时镜像版本与项目 Java 版本不一致的问题；同步单体、微服务六套后端，按 Java 8、17、25 分别使用对应的 Eclipse Temurin JRE 镜像，由 [@陈晨成](https://gitee.com/chenchenche)  贡献 [!272](https://gitee.com/zhijiantianya/yudao-cloud/pulls/272)

系统管理专区：

- 【修复】修复 OAuth2 客户端自由输入字段缺少确认提示、固定宽度及窄屏双列布局挤压输入区域的问题，同步修复 Vue3 的标签输入；修复 Naive、TDesign 字典编辑时类型字段未正确禁用的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) 、[Vue3 9bd6a91286](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/9bd6a91286573af70874ebd9c23d73177dd8001d) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复用户与字典导出遗漏部门、字典类型筛选，字典编辑未锁定类型、颜色值保存后无法正确回显，菜单树全部展开/收起无效，用户导入移除文件后仍提交旧文件，以及密码长度校验与后端不一致的问题；邮件日志详情按编号重新加载，移除无后端接口支持的邮件日志导出，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 e75b169b8e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e75b169b8e4222640090885db1058eadf83a67ac) 、[Vben5.0 936b57d5a5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/936b57d5a5df306495865780595be8fae185f56a) 、[Vben5.0 48a9ae6865](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/48a9ae68654fba3c39702a3de6c0617b07b95775) 、[Vue3 4436f13f10](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/4436f13f10041b9fd162065933d3d40f1e8ef553)

基础设施专区：

- 【修复】修复 Vben5 代码生成导入将主数据源编号 `0` 误判为未选择、无法导入表的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复 Vben5 三套 Schema 生成模板的普通表单及主子表标签宽度不足的问题；统一使用固定 `120px`，保留长字段注释换行及输入控件空间，同步更新生成测试快照，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [cb8b82032b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/cb8b82032b6cf5730b5d7bc16e20cca6fd25f4c4)
- 【修复】修复前端代码生成模板中字典多选、日期与树选择属性不生效，导入移除文件后仍提交旧文件，主子表明细遗漏、临时编号误提交、必填校验缺失及切换主表后残留旧数据的问题；补齐 Vben5 工具方法与组件导入，修正 Element Plus 工具栏标签、API 导入路径和 Vue3 单选多选值绑定，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [3ed98e152a](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/3ed98e152a0c3efd22dcd26dfeecbbdb60bfb52f)
- 【修复】修复手工修改代码生成配置时，模块名、业务名及类名缺少格式校验，导致生成无法编译的 Java 代码的问题；增加名称格式校验，由 [@huanghaiwei123](https://github.com/huanghaiwei123)  贡献 [#1261](https://github.com/YunaiV/ruoyi-vue-pro/pull/1261) ，对应 [#1252](https://github.com/YunaiV/ruoyi-vue-pro/issues/1252)
- 【修复】修复代码生成修改类名不生效、清空字典类型不生效、未选表时导入弹窗无法解锁、代码预览复制文件失败，错误日志详情不显示异常堆栈、调度日志导出遗漏任务筛选，以及执行一次定时任务后列表未刷新的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 5eb637c7dc](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/5eb637c7dc224dbc05f553b8e3c35a8ecdc1b12c) 、[Vben5.0 e75b169b8e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e75b169b8e4222640090885db1058eadf83a67ac) 、[Vben5.0 936b57d5a5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/936b57d5a5df306495865780595be8fae185f56a) 、[Vben5.0 a6cb282d30](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a6cb282d30c066c7d96d73297d6d677773f08684)

工作流专区：

- 【修复】修复 BPM 自动审批在事务完成后执行时，因事务同步未激活导致任务已显示通过但流程无法继续推进的问题；自动通过、自动拒绝使用独立事务执行，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [df3489c4f2](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/df3489c4f238caab7afe1e959f75c6bd9b303e4d) ，对应 <https://wx.zsxq.com/group/88858522214142/topic/22258281454841411>
- 【修复】修复从“我的流程”查看他人审批中的流程时表单字段权限为空、导致只读表单展示全部字段的问题；校验任务归属流程和当前用户，无待办的发起人回落到发起人节点并降级为只读，补充 Flowable 集成测试，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [61ca559f97](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/61ca559f97b82d04e181c403dccbb8c4eb105822) ，由 @ChenTao 反馈 <https://t.zsxq.com/b6jjQ>
- 【修复】优化 BPM 加减签任务的状态流转，修复等待任务越权操作、审批中重复操作及减签权限校验问题，补充多层加减签和拒绝场景的 Flowable 集成测试，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [8dc18cb413](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/8dc18cb413)
- 【修复】修复 Simple 流程图初始已有数据时不展示的问题，并修正条件弹窗取消后污染原配置、触发器误将发起人列为可修改字段，以及发起人条件摘要显示变量名的问题，由 [@Jason](https://gitee.com/jason-zhou)  贡献 [!909](https://gitee.com/yudaocode/yudao-ui-admin-vue3/pulls/909) ，同步修复 Vue2、Vben5.0
- 【修复】修复新建模型首次发布丢失模型编号、校验失败仍继续发布，重新发起丢失嵌套表单字段、只读字段仍进行必填校验，请假天数计算与审批节点预测不更新，以及请假取消使用错误流程编号的问题；监听器显示中文事件名称并提交 Flowable 英文事件值，补齐模型与审批操作权限，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vue3 a7cfb5e59e](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/a7cfb5e59e0ffc738fca1d4beb4665b8d5bc7aa2) 、[Vue3 1faa40590e](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/1faa40590e78f16c9db677f6a9795556458a6470) 、[Vue3 6022ef0534](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/6022ef0534bf5ac4a4bba9d215078821eb8c2602)

CRM 客户管理专区：

- 【修复】修复合同切换客户、商机后残留旧产品与金额，商机和联系人预填客户未锁定，详情转移参数错配、转移后仍刷新无权访问的详情，客户权限判断使用错误编号，回款切换客户后残留合同与计划，以及导入移除文件后仍提交旧文件的问题；修正排行榜接口、待进入公海客户查询和合同关联详情跳转，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 d16a3e7504](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/d16a3e75047547ad73e436bd974125c0fcf9fa1c) 、[Vben5.0 5eb637c7dc](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/5eb637c7dc224dbc05f553b8e3c35a8ecdc1b12c) 、[Vben5.0 b236903b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b236903b3880499123e1b26bd1c7caf77f1cf906) 、[Vben5.0 a5704b556d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a5704b556d17db4f2f7af0b65e54912109b1485b)

ERP 进销存专区：

- 【修复】修复按仓库查询库存却返回全仓库存、订单带出数量为空时丢失明细、盘点切仓后盈亏未重算，收付款抵扣行无法提交、合计使用应收应付金额，清空或删除明细后合计残留，以及编辑采购订单重建明细编号的问题；修正销售出库和退货的其他费用计算，销售订单及其它出入库支持零单价，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vue3 f9dc327eee](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/f9dc327eee59f05f12eeb791e01fd5fd86360cb9) 、[Vben5.0 0cf50e028c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0cf50e028cc66bb404ad5248e58a3af427b3c735) 、[Vben5.0 2b1a0112de](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/2b1a0112de8260cb7707f25dedc20a321e48b347) 、[后端 4843ff5774](https://gitee.com/yudaocode/ruoyi-vue-pro/commit/4843ff5774e25155a68d6f421403eb7e090da7b9) 、[Vben5.0 48a9ae6865](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/48a9ae68654fba3c39702a3de6c0617b07b95775) 、[Admin Uniapp 802371e832](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/802371e832340ea0f73a301d02f412d7366622b5)

FMS 财务管理专区：

- 【修复】修复结转模板分类无法切换、弹窗中录凭证快捷键误操作背景凭证，切换辅助核算类别后残留搜索条件，以及账簿选择深层科目后未展开祖先节点的问题；添加账套成员时禁选已有成员，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vben5.0 e78a51f356](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e78a51f3568ae37414c0ffddc5e9c22b9b797648) 、[Vben5.0 2b1a0112de](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/2b1a0112de8260cb7707f25dedc20a321e48b347) 、[Vben5.0 48a9ae6865](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/48a9ae68654fba3c39702a3de6c0617b07b95775)

HRM 人力资源专区：

- 【修复】修复 Vben5 员工配置、考勤明细、薪资记录及绩效明细等表格手动加载的数据被初始空配置覆盖，导致回填或详情不显示的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复空直属上级触发员工空编号查询并提示不能为空、员工选择弹窗部门筛选与嵌套弹窗回填异常、教育经历教学方式显示不完整，以及部门详情员工表格高度过小的问题；修复工作台日历备忘录不显示、个人工作台首次加载及绑定员工后返回缓存页面无法恢复的问题，同步修复 Vue3、Admin Uniapp 的同类问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 5541654ae3](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/5541654ae3008709a2f0a8a4b7151b7d163707bb) 、[Vben5.0 f43a9bade2](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/f43a9bade2ce58bfe6e76626d630c6ae254de73b) 、[Vben5.0 dcfdf1d367](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/dcfdf1d36737c8c8cd7a64de00ce94bf175657f5) 、[Vben5.0 0d4ac12c49](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0d4ac12c4925114ac6ef642e0cc27fd9b4adbf5b) 、[Vben5.0 1fbdc90d20](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/1fbdc90d207d6ba2e2417adc158716a4b236a1b6) 、[Vben5.0 bd1655e507](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/bd1655e50742bd2691faa5e3bac0aafb8945942d) 、[Vue3 9264bf02b3](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/9264bf02b3e6e3c2f62336a6fc1ae49d7ea00628) 、[Vue3 6d4b434d58](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/6d4b434d58bfca58f78ed06aea84ea7b98d8430d) 、[Admin Uniapp dd8ada75c8](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/dd8ada75c8fd90096d049aeb3f3f702f55c5d427) ，对应 <https://t.zsxq.com/YHxF6>、<https://t.zsxq.com/k3m2R>
- 【修复】修复员工编辑丢失编号、面试安排更新缺少候选人编号，补录打卡联动失效与时间戳显示异常，社保月表停止参保按钮无法启用、刷新后残留勾选，以及招聘薪资/年龄清空与面议、不限切换异常的问题；绩效申诉提交附件数组，部门选择支持搜索与独立多选，修复社保详情编辑按钮无法正常显示和操作，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 dcddf5c9b3](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/dcddf5c9b3cd113bcd9230f5854fc5d158831593) 、[Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vben5.0 6614e3af29](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/6614e3af29f2ae65afcfe1681521c1237f71d37e) 、[Vben5.0 e971d6b7ea](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e971d6b7ea039667ff8c73df48cd6eea58b35062) 、[Vben5.0 48a9ae6865](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/48a9ae68654fba3c39702a3de6c0617b07b95775) 、[Admin Uniapp 802371e832](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/802371e832340ea0f73a301d02f412d7366622b5)

IM 即时通讯专区：

- 【修复】修复文本消息同时提及多个用户时渲染报错，表情上传后宽高未自动回填，跳转消息列表时发送人、接收人或群组筛选未回显，以及好友申请游标为 0 时被遗漏的问题；修复 Vue2、Vue3 音视频通话切换时断开异常被吞掉的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 5eb637c7dc](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/5eb637c7dc224dbc05f553b8e3c35a8ecdc1b12c) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 00c26170ff](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/00c26170fff17e5f780e8e3b5c794fda2e75d9ab) 、[Vue2 c029879064](https://gitee.com/yudaocode/yudao-ui-admin-vue2/commit/c02987906420f2f3aea45f8d797add29cdd6714c) 、[Vue3 02b96e32e1](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/02b96e32e1b18bf02fc605c18b919e1d7a52128f)

IoT 物联网专区：

- 【修复】修复设备上报与回复日志在同毫秒写入 TDengine 时互相覆盖、导致消息日志丢失的问题；使用 `ts + id` 复合主键，补齐空消息编号并保证同毫秒查询排序稳定（本次代码修复仅限 jdk25），由 [@dzk](https://gitee.com/iamdzk)  贡献 [!1598](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1598) ，对应 <https://t.zsxq.com/YP2ao>
- 【修复】修复 IoT 旧连接关闭异常导致设备重连失败、旧 MQTT 连接注销时误删新连接，以及离线消息发送失败时残留连接映射的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [73ac8f7ebf](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/73ac8f7ebf170e3f13020170a2a0dca91666f09c) ，对应 <https://t.zsxq.com/sG9Al>
- 【修复】修复 Modbus 配置缺少必填参数时返回系统异常的问题，改为返回明确的业务错误提示，由 [@huanghaiwei123](https://github.com/huanghaiwei123)  贡献 [#1262](https://github.com/YunaiV/ruoyi-vue-pro/pull/1262) ，对应 [#1260](https://github.com/YunaiV/ruoyi-vue-pro/issues/1260)
- 【修复】修复 Redis 数据流转配置缺少数据结构并丢失已有配置，设备零经纬度不显示、导入移除文件后仍使用旧文件、跨页批量勾选遗漏设备，以及设备日志入口未打开日志页签的问题；同步物模型表结构时仅处理指定产品，失败时返回异常，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 4a944940f9](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/4a944940f915bd6dd70ec750d99729a444b4d635) 、[Vben5.0 0cf50e028c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0cf50e028cc66bb404ad5248e58a3af427b3c735) 、[Vben5.0 76882053a4](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/76882053a499e159b831e2d9777d1679c2c43882) 、[后端 90d358a90e](https://gitee.com/yudaocode/ruoyi-vue-pro/commit/90d358a90e5df6060b1d3ce21ea51f80f0130ba4)

商城专区：

- 【修复】修复注册发券时过期模板中断整批新人券发放的问题，过滤过期模板并逐模板处理发放异常，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1256](https://github.com/YunaiV/ruoyi-vue-pro/pull/1256) ，对应 [#1255](https://github.com/YunaiV/ruoyi-vue-pro/issues/1255)
- 【修复】修复商品子表单校验失败仍提交、删除属性后 SKU 表头残留，优惠券商品/分类编辑不回显、运费模板新建报错，订单调价浮点误差、售后拒绝原因无法提交，以及订单自提门店多选和活动时间筛选无效的问题；核销前展示订单预览并确认，限制已发货订单再次发货，拼团成员按正确团长查询并显示跨页团长昵称，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 a5704b556d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a5704b556d17db4f2f7af0b65e54912109b1485b) 、[后端 1ad8b5291b](https://gitee.com/yudaocode/ruoyi-vue-pro/commit/1ad8b5291bf42861626f082f21521d52ee5892b1) 、[Vue3 5b550f4123](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/5b550f4123ef5e057d553583ea4004d2490e6a5a)

会员中心专区：

- 【修复】修复会员优惠券查询未限定当前会员、收藏商品金额放大 100 倍，余额流水在钱包编号加载前发出无范围查询，积分配置为空时报错，以及余额/积分调整缺少非零和非负校验的问题；修正积分与成长值时间筛选参数，编辑会员新增标签后及时更新选项，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 0cf50e028c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0cf50e028cc66bb404ad5248e58a3af427b3c735) 、[Vben5.0 b236903b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b236903b3880499123e1b26bd1c7caf77f1cf906) 、[Vben5.0 a6cb282d30](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a6cb282d30c066c7d96d73297d6d677773f08684)

MES 制造执行专区：

- 【修复】修复自动编号输入控件宽度不足、编号及生成按钮被挤压的问题，同步修复 Vue3；修复 Vben5 维修明细等手动表格加载后数据被空配置覆盖的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) 、[Vue3 9bd6a91286](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/9bd6a91286573af70874ebd9c23d73177dd8001d) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复不同自动编码规则允许配置相同固定字符前缀的问题，新增、修改分段时校验跨规则前缀冲突，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1254](https://github.com/YunaiV/ruoyi-vue-pro/pull/1254) ，对应 [#1253](https://github.com/YunaiV/ruoyi-vue-pro/issues/1253)
- 【修复】修复条码更新时业务对象唯一性校验未排除自身，导致误报条码已存在的问题，并补齐点检保养方案编码枚举，由 [@Crab](https://gitee.com/craa)  贡献 [!1599](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1599)
- 【修复】修复条码自动生成开关提交失败、盘点结果必填字段错误禁用、检测值未填时提交字符串 undefined，切换物料分类或批次管理后表单不联动，以及清空通知单时误清客户、供应商和联系方式的问题；修正设备、物料及销售日期筛选与分类导出条件，补齐详情和节假日查询权限，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 247e1b7723](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/247e1b7723a7b3987e2bede8c95c3e4f3a2508d6) 、[后端 1ad8b5291b](https://gitee.com/yudaocode/ruoyi-vue-pro/commit/1ad8b5291bf42861626f082f21521d52ee5892b1) 、[Vue3 4436f13f10](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/4436f13f10041b9fd162065933d3d40f1e8ef553) 、[Admin Uniapp 802371e832](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/commit/802371e832340ea0f73a301d02f412d7366622b5)

微信公众号专区：

- 【修复】修复统计图日期重复、乱序和缺失日期错位，新增标签未提交公众号编号，重置查询丢失公众号编号、切换菜单后回复内容串用，以及素材选择弹窗列表为空的问题；草稿正文图片使用微信素材上传，上传请求读取当前登录令牌，自动回复页签切换回到第一页，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 c603effae4](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/c603effae4d7fafb91917337915923543b321421) 、[Vben5.0 0cf50e028c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0cf50e028cc66bb404ad5248e58a3af427b3c735) 、[Vben5.0 b236903b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b236903b3880499123e1b26bd1c7caf77f1cf906) 、[Vben5.0 0f361bcfd1](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0f361bcfd1b52debdb7a4b87030a9fa07637b490)

OA 办公自动化专区：

- 【修复】修复 Vben5 出差、报销明细及任务相关表格手动加载后数据被初始空配置覆盖的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复请假、笔记和计划附件提交类型错误、多选上传重复首附件或误删同名附件，计划报表切换日期/类型后查询不生效，笔记切换共享场景仍查询个人笔记，以及联系人场景筛选使用旧条件的问题；转正申请与邮箱授权码禁止仅填写空格，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 247e1b7723](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/247e1b7723a7b3987e2bede8c95c3e4f3a2508d6)

支付中心专区：

- 【修复】修复 Vben5.0 支付渠道选择 PEM、CRT、P12 证书后误调用通用文件上传接口、提示文件类型不支持的问题；证书在本地读取并回填，P12 使用 Base64，支持重复选择替换，同步 web-antd、web-antdv-next、web-ele，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 455d8b03b5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/455d8b03b5da400530e276471f4aa2ec9e546f3f) ，对应 <https://t.zsxq.com/2mODE>
- 【修复】修复同一钱包并发消费、充值时交易流水余额不连贯的问题，更新钱包后重新查询余额生成流水，由 [@dadiyang](https://github.com/dadiyang)  贡献 [#1258](https://github.com/YunaiV/ruoyi-vue-pro/pull/1258) ，对应 [#1257](https://github.com/YunaiV/ruoyi-vue-pro/issues/1257)
- 【修复】修复支付单元测试 Redis 配置缩进错误，导致指定连接参数不生效的问题；同步修复六套后端其他模块的同类配置，Spring Boot 2 使用 `spring.redis`，Spring Boot 3、4 使用 `spring.data.redis`，由 [@kungge](https://github.com/kungge)  贡献 [#324](https://github.com/YunaiV/yudao-cloud/pull/324)
- 【修复】修复订单、退款、钱包及示例单金额未正确分转元，提现金额单位提交错误、条码支付缺少确认入口、扫码支付二维码未打开，以及微信 v2 证书按文本读取导致内容损坏的问题；修正支付渠道配置、异步回调内容读取与首次进入收银台的支付状态同步，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 b236903b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b236903b3880499123e1b26bd1c7caf77f1cf906) 、[Vben5.0 678949dfbe](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/678949dfbe7ff725d70dd33be3504cdbb671a1f2)
- 【修复】修复交易订单取消后关联支付单未及时关闭的问题；事务提交后异步关闭会员取消、支付超时订单的支付单，逐个处理重复支付拓展单，保留渠道已支付和系统异常状态，并补齐支付宝、微信、钱包及模拟支付渠道的关单处理，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [5d67f1fe3b](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/5d67f1fe3b5e72ffab67808ed592f204fff05099) ，对应 <https://t.zsxq.com/dlFQA>
- 【修复】修复支付转账结果通知的渠道错误反馈与并发状态竞争处理，避免已成功转账被旧关闭结果误报；网络异常保留待确认状态供后续同步，并补充渠道错误、通知异常及并发状态测试，由 [@芋道源码](https://gitee.com/zhijiantianya) 、[@Lord丶冷轩](https://gitee.com/wsc_lord)  修复 [!1345](https://gitee.com/zhijiantianya/ruoyi-vue-pro/pulls/1345) ，落地提交 [c8236e2514](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/c8236e2514)
- 【修复】修复退款、转账发起在渠道异常或网络失败时被错误终态化、重复发起并发竞态及待确认状态丢失渠道单号的问题；支付单创建与重试增加 Redis 锁，首次钱包创建使用独立事务，外层事务回滚时保留支付侧状态和通知重试能力，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 ed24181e71](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/ed24181e710e62d7b65f9357073516d99771f9ac) ，对应 [退款重试讨论](https://t.zsxq.com/JRLye) 、[转账状态讨论](https://t.zsxq.com/gDETH)
- 【修复】修复微信转账在用户 24 小时未确认后无法重新发起的问题；保留关闭渠道单号，确认微信渠道已终态关闭后生成新的渠道转账单号，网络异常和取消中状态不再误判为关闭，避免重复转账，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 112cd7528c](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/112cd7528c20941ed91e1105ea667d8f421338d3) ，对应 [ID0PFR](https://gitee.com/yudaocode/yudao-mall-uniapp/issues/ID0PFR)
- 【修复】修复微信支付订单重复提交时每次新建支付订单拓展的问题；复用待支付拓展单并按订单加锁，渠道下单异常时确认渠道订单已关闭后才创建新拓展单，避免重复支付，同时保留支付宝、微信付款码等渠道的原有行为，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [dbcea51d28](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/dbcea51d28e46933b4c5668b8416d7d98b693c5e)

PMS 项目管理专区：

- 【修复】修复工作项从迭代拖回待规划时，个人排序历史删除记录触发唯一键冲突的问题，通过项目行锁保证个人排序唯一，并统一排序与项目删除的加锁顺序；已有数据库需移除 `pms_work_item_user_sort` 表的冲突唯一索引，保留普通查询索引。修复 Vue3 + Element Plus 的项目、迭代详情切换页签后高级筛选浮层未关闭的问题，保留筛选条件，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [后端 c452b0729d](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/c452b0729d5ee255b34aafd4d91b1ab4b068591f) 、[Vue3 a333fde5c](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/a333fde5c023f1abb39044a60263ab3c8b7f030d) ，对应 <https://t.zsxq.com/V48Hl>
- 【修复】修复新建工作项时，在项目或事项类型尚未加载前发起缺参查询并提示不能为空的问题，以及工作项导入弹窗标签换行的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 c67b7c8d5b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/c67b7c8d5b40a1e31fcf78643fcc35a0c23f31fc) 、[Vben5.0 df0585078c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/df0585078c6488bb527c539184ed7552de416621) ，对应 <https://t.zsxq.com/Ogn3o>
- 【修复】修复项目模板筛选事项类型后保存抛出 DataCloneError、工作项导入选文件后仍提示未上传、操作迭代时误跳详情，以及工作项导出遗漏当前关键字的问题；取消关注后正确刷新，项目操作保留分组筛选，无分组查询权限时仍可初始化项目列表，并补齐归档、回收与移动分组权限，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 93ad7599e5](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/93ad7599e5e756559ceb7e96d0a885f55c90f032) 、[Vben5.0 6614e3af29](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/6614e3af29f2ae65afcfe1681521c1237f71d37e) 、[Vue3 4dff2cb884](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/4dff2cb8844d00d462c6c99dc2fbd36d63dab3cb) 、[Vben5.0 e971d6b7ea](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e971d6b7ea039667ff8c73df48cd6eea58b35062) 、[Vue3 78236d0bbd](https://gitee.com/yudaocode/yudao-ui-admin-vue3/commit/78236d0bbdbbf8b0030c68d3323d2fa48143bce5) ，对应 <https://t.zsxq.com/7Hcjx>

AI 大模型专区：

- 【修复】修复 Function 工具在 SDK 异步回调线程中因类加载器不一致而解析失败的问题，显式注册工具回调，并补充本地 AI 工具调用、MCP Server 共用回调及工具上下文说明（本次代码修复仅限 jdk25），由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [c8a584c51e](https://gitee.com/zhijiantianya/ruoyi-vue-pro/commit/c8a584c51e29509891bb33d329174251f3327645) ，对应 <https://t.zsxq.com/pAz7V>
- 【修复】修复新增工作流路由缺参、工作流描述无法保存、新增知识库分段丢失文档编号，普通用户编辑个人聊天角色误用管理接口，以及知识引用点击后无法打开的问题；修正测试参数与绘图搜索绑定、工作流运行失败提示、直传文档地址和模型编辑字段联动，补齐文档/分段启用权限，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 eb491cdbec](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/eb491cdbec1adaa599c2885385599e6a0cf67fe3) 、[Vben5.0 a3011fed0b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a3011fed0b4462b2c96f031c162329d7e553103f) 、[Vben5.0 c603effae4](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/c603effae4d7fafb91917337915923543b321421) 、[Vben5.0 b236903b38](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/b236903b3880499123e1b26bd1c7caf77f1cf906) 、[Vben5.0 678949dfbe](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/678949dfbe7ff725d70dd33be3504cdbb671a1f2)

WMS 仓储管理专区：

- 【修复】修复 Vben5 仓储单据、库存列表及展开明细中的多行商品信息被单行溢出配置截断的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复 SKU 选择弹窗跨页勾选丢失，商品重置和导出遗漏分类树条件，分类搜索子节点时丢失父节点，单据数据组装异常后弹窗无法解锁，以及盘点编辑初始化金额未按数量与单价重算的问题；打印前清空旧数据并等待绘制，避免重复打印与旧内容残留，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 dcddf5c9b3](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/dcddf5c9b3cd113bcd9230f5854fc5d158831593) 、[Vben5.0 e75b169b8e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e75b169b8e4222640090885db1058eadf83a67ac) 、[Vben5.0 e78a51f356](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e78a51f3568ae37414c0ffddc5e9c22b9b797648) 、[Vben5.0 0cf50e028c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0cf50e028cc66bb404ad5248e58a3af427b3c735) 、[Vben5.0 48a9ae6865](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/48a9ae68654fba3c39702a3de6c0617b07b95775)

管理后台公共组件专区：

- 【修复】修复 Vben5 的 API 选择、级联及树选择组件在自定义模型绑定下，选择后值未回写、编辑回填与清空不同步的问题；保留 Antd、Antdv Next 既有绑定方式，修正 TDesign 树选择器选项列表为空的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 e5cb3ed83c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e5cb3ed83c00e30d55b1c682d9a94a6c5d7ff8a7) ，感谢运20反馈 <https://t.zsxq.com/aDrjs>
- 【修复】修复 Vben5 多个业务表单标签宽度不足导致不必要换行的问题，包括短信 API 模板编号等较长标签；按实际布局调整已验证的标签宽度，保留动态标签的固定宽度，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 0a48fa2f6d](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0a48fa2f6dcd29fdfc8e5c779f856a21aacdc24e) ，对应 <https://t.zsxq.com/hYxlG>
- 【修复】修复 Antdv Next 部门树、物料分类树在窄屏幕下文字换行错位的问题；长节点保持单行并支持横向滚动，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 28d89b794b](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/28d89b794b2630377b5123483835d08531b8a618) ，对应 <https://t.zsxq.com/lEuwN>
- 【修复】修复 Element Plus 表单清空、搜索、多选、输入长度与数值约束等属性未生效，上传控件覆盖调用方文件大小限制，以及 FormCreate 部门多选自动选中子部门的问题；修复 Vue2 未知语言代码块缺少复制按钮、条件字段新增后不响应，以及字符串占位符格式化报错的问题，由 [@芋道源码](https://gitee.com/zhijiantianya)  修复 [Vben5.0 71e132714c](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/71e132714c73f166cff50fee947227a45b362a19) 、[Vben5.0 9fc5d51a8e](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/9fc5d51a8ee826e8f58a9b65c6ff9ebec1a3ab46) 、[Vben5.0 a6cb282d30](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/a6cb282d30c066c7d96d73297d6d677773f08684) 、[Vben5.0 e971d6b7ea](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/e971d6b7ea039667ff8c73df48cd6eea58b35062) 、[Vue2 2c6294ec9d](https://gitee.com/yudaocode/yudao-ui-admin-vue2/commit/2c6294ec9d0ec168a5dc2d7479660f877353d84a) 、[Vue2 c029879064](https://gitee.com/yudaocode/yudao-ui-admin-vue2/commit/c02987906420f2f3aea45f8d797add29cdd6714c)
- 【修复】修复 Antdv Next 日期、时间范围、输入框附加内容与表单设计器的运行时兼容问题，以及三套前端财务页面无法加载、表单联动金额未回写、支付应用新增报错等问题，由 [@XuZhiqiang](https://gitee.com/xzq0723)  贡献 [!389](https://gitee.com/yudaocode/yudao-ui-admin-vben/pulls/389) ，本地合并及补修见 [Vben5.0 0b855a7e79](https://gitee.com/yudaocode/yudao-ui-admin-vben/commit/0b855a7e79b7ba7eb1ae8c8f966200917c7e1edc)
