# AI 唱歌修音产品 研发对接版 PRD v0.1

## 1. 文档定位

本文件用于把主 PRD 落到研发可执行层，重点解决以下问题：

1. 按端拆清楚职责边界
2. 按项目拆清楚交付范围
3. 明确推荐的工程划分
4. 明确核心数据对象、接口和状态流转
5. 给排期、联调、测试提供同一份基线

适用对象：

- 产品
- 设计
- iOS / Android / 跨端客户端
- 服务端
- 算法端
- 测试
- 数据与增长

主需求文档见 [docs/PRD.md](/Users/casper/Documents/try/vocalglow/docs/PRD.md)。

接口字段冻结版见 [docs/PRD_API_Freeze.md](/Users/casper/Documents/try/vocalglow/docs/PRD_API_Freeze.md)。

测试用例与联调清单见 [docs/PRD_Test_Integration.md](/Users/casper/Documents/try/vocalglow/docs/PRD_Test_Integration.md)。

支付与会员边界补充说明见 [docs/PRD_Billing_Membership.md](/Users/casper/Documents/try/vocalglow/docs/PRD_Billing_Membership.md)。

---

## 2. 研发对接范围与冻结前提

### 2.1 本文默认前提

- 目标平台：移动端 App
- MVP 只做单人单轨人声处理
- 首版模板固定 4 个：自然、流行、抒情、直播感
- 首版编辑参数固定 5 个：修音强度、清晰度、空间感、人声音量、伴奏音量
- 首版不做视频导出、多轨编辑、社区、声线训练
- 首版允许游客体验，但关键能力需要登录或订阅承接

### 2.2 本文交付目标

本文完成后，应满足以下研发对齐要求：

1. 各端知道自己负责什么
2. 项目经理可以按项目排期
3. 联调可以按链路推进
4. 测试可以按状态和异常做用例
5. 主 PRD 不再承担实现细节文档职责

---

## 3. 按端拆分

### 3.1 端划分总表

| 端 | 目标 | 主要责任 | 是否首版必需 |
|----|------|----------|-------------|
| 用户端 App | 让用户完成创作、试听、导出 | 页面、交互、播放、录音、导入、导出触达、订阅拦截 | 是 |
| 服务端 | 管理项目、文件、任务、导出、账号权益 | 业务编排、数据存储、任务调度、权限判断 | 是 |
| 算法端 | 输出可感知提升的处理结果 | 音频分析、修音、模板生成、微调渲染、导出渲染 | 是 |
| 数据与测试支撑 | 保证可观测、可验证、可灰度 | 埋点、监控、日志、测试基线、验收数据 | 是 |

### 3.2 用户端 App

目标：

- 打通首页到导出的主链路
- 把复杂处理隐藏在简单交互后面
- 让用户明确感知前后对比和导出结果

模块拆分：

1. 启动与引导模块
2. 登录与游客模块
3. 首页与作品入口模块
4. 文件导入模块
5. 录歌模块
6. AI 处理中模块
7. 修音编辑模块
8. 导出模块
9. 作品管理模块
10. 订阅与设置模块

跨页面公共能力：

- 路由管理
- 页面状态恢复
- 草稿缓存
- 全局错误提示
- 权限申请
- 音频播放控制中台
- 上传与下载状态管理

客户端必须交付的结果：

- 全主链路页面和状态完整可用
- 编辑页播放器和 A/B 对比可用
- 导出页和导出结果浮层可用
- 免费与 Pro 拦截逻辑可用
- 基础埋点可上报

客户端主要风险：

- 音频播放切换不稳定
- 录音缓存丢失
- 模板切换等待过长
- 导出回退状态不清晰

### 3.3 服务端

目标：

- 把客户端的操作转换为稳定的业务对象和处理任务
- 对外提供统一、可回溯、可扩展的接口层

服务端职责边界：

1. 账户与登录
2. 项目与作品管理
3. 文件上传与元信息管理
4. AI 处理任务编排
5. 编辑态数据保存
6. 导出任务管理
7. 订阅与额度判断
8. 埋点与日志透传

服务端必须交付的结果：

- 项目生命周期管理闭环
- 文件和任务可追踪
- 编辑结果和导出结果可回查
- 权限判断统一在服务端收口
- 异常和状态码统一输出

服务端主要风险：

- 文件和任务状态不一致
- 重复提交导致脏数据
- 免费额度和会员状态判断冲突
- 长任务状态回传不稳定

### 3.4 算法端

目标：

- 稳定地产出“明显更好听”的可用结果
- 让模板切换和参数微调具备可控延迟

算法端职责边界：

1. 输入标准化
2. 人声有效性判断
3. 音高/节奏/噪声分析
4. 基础修音
5. 4 个模板版本生成
6. 参数化微调渲染
7. 导出渲染
8. 错误码和失败原因回传

算法端必须交付的结果：

- 标准化后的处理输入
- 基础修后结果
- 4 个模板结果或等效可切换结果
- 参数化试听结果
- 导出结果

算法端主要风险：

- 输入质量波动大
- 模板切换耗时不可控
- 参数微调结果和模板结果不一致
- 渲染失败后缺少可回退版本

### 3.5 数据与测试支撑

目标：

- 保证主链路可观测、可回归、可验收

职责：

1. 埋点命名与口径统一
2. 核心漏斗看板
3. 异常日志与任务监控
4. 联调测试用例
5. 验收用例
6. 回归基线

---

## 4. 按项目拆分

### 4.1 项目拆分总表

| 项目 | 项目目标 | 参与端 | 优先级 |
|------|----------|--------|--------|
| PJT-01 工程基线与主链路骨架 | 建起可跑的创作主链路骨架 | 用户端 App、服务端、数据测试 | P0 |
| PJT-02 音频输入与 AI 处理链路 | 打通录音/导入到 AI 处理结果 | 用户端 App、服务端、算法端 | P0 |
| PJT-03 编辑试听与参数保存 | 打通模板切换、微调、自动保存 | 用户端 App、服务端、算法端 | P0 |
| PJT-04 导出、分享与订阅 | 打通导出闭环和基础变现 | 用户端 App、服务端、算法端、数据测试 | P0 |
| PJT-05 作品管理、埋点与稳定性 | 提升复用、可观测和灰度能力 | 用户端 App、服务端、数据测试 | P1 |

### 4.2 PJT-01 工程基线与主链路骨架

项目目标：

- 先把“首页 → 输入 → 处理 → 编辑 → 导出”主链路骨架跑通

范围：

- App 基础路由
- 登录/游客态骨架
- 项目创建能力
- 文件上传链路骨架
- 任务轮询骨架
- 页面状态骨架
- 基础埋点接入框架

参与端交付：

**用户端 App**

- 页面骨架
- 路由和导航
- 全局错误提示
- 登录态与游客态切换

**服务端**

- 用户信息接口
- 项目创建接口
- 文件上传占位接口
- 任务查询占位接口

**数据与测试**

- 主链路冒烟用例
- 首批核心事件定义

验收标准：

- 新用户能从首页进入主链路
- 页面跳转不依赖人工 Mock 修改
- 项目和任务 ID 能在主链路上贯通

### 4.3 PJT-02 音频输入与 AI 处理链路

项目目标：

- 把“录音/导入”稳定转成“可进入编辑页的处理结果”

范围：

- 麦克风录音
- 本地文件导入
- 伴奏导入
- 音频标准化
- AI 处理任务创建和状态回传
- 处理中页状态展示

参与端交付：

**用户端 App**

- 录歌页
- 文件导入浮层
- 伴奏选择页
- AI 处理中页
- 录音缓存和上传状态管理

**服务端**

- 文件上传接口
- 处理任务创建接口
- 任务状态查询接口
- 处理中间结果持久化

**算法端**

- 输入标准化
- 有效性判断
- 基础分析与基础修音
- 推荐模板输出

验收标准：

- 用户可通过录音或导入进入编辑页
- 处理失败时能给出明确错误和重试路径
- 处理任务状态可稳定轮询

### 4.4 PJT-03 编辑试听与参数保存

项目目标：

- 把编辑页做成首版真正可用的核心页面

范围：

- 原声/修后 A/B 切换
- 模板切换
- 5 个滑杆微调
- 播放器控制
- 自动保存
- 重新处理

参与端交付：

**用户端 App**

- 编辑页 UI 和交互
- 播放控制中台
- 滑杆组件和状态反馈
- 自动保存提示和离开确认

**服务端**

- 获取模板和默认参数
- 模板切换接口
- 微调提交接口
- 保存编辑结果接口

**算法端**

- 模板结果切换
- 微调渲染
- 失败回退能力

验收标准：

- 同一作品可稳定做 A/B 对比
- 模板切换成功率可接受
- 滑杆调整能生成可试听结果
- 自动保存不丢状态

### 4.5 PJT-04 导出、分享与订阅

项目目标：

- 让用户从满意结果顺畅走到拿到成品，并完成基础转化

范围：

- 导出设置页
- 导出任务创建与轮询
- 导出成功浮层
- 本地保存 / 系统分享
- 免费版 / Pro 权益判断
- 订阅拦截浮层

参与端交付：

**用户端 App**

- 导出页
- 导出进度和失败态
- 导出成功浮层
- 分享调用
- 订阅拦截

**服务端**

- 导出任务创建接口
- 导出状态查询接口
- 下载地址下发
- 会员和额度判断
- 购买结果同步

**算法端**

- 人声版导出渲染
- 人声 + 伴奏版导出渲染
- 标准音质和高清音质渲染分层

**数据与测试**

- 导出漏斗埋点
- 转化链路用例

验收标准：

- 用户可以完整导出一个可用结果
- 免费限制和会员权益不冲突
- 导出失败可以重试

### 4.6 PJT-05 作品管理、埋点与稳定性

项目目标：

- 让产品可复用、可观测、可灰度

范围：

- 我的作品列表
- 重命名 / 删除 / 复制
- 继续编辑 / 再次导出
- 埋点补齐
- 异常监控
- 崩溃与草稿恢复

参与端交付：

**用户端 App**

- 我的作品页
- 列表操作弹窗
- 崩溃恢复提示

**服务端**

- 项目列表接口
- 重命名 / 删除 / 复制接口
- 日志聚合
- 异常统计

**数据与测试**

- 漏斗看板
- 错误码分布
- 回归用例和压测清单

验收标准：

- 用户可以重复使用已有作品
- 关键链路有埋点和监控
- 主链路异常可以定位到端和项目

---

## 5. 推荐工程划分

### 5.1 推荐项目边界

如果采用多项目拆分，建议按以下边界建设：

| 项目名 | 类型 | 责任 |
|--------|------|------|
| `mobile-app` | 用户端 App | 页面、交互、播放、录音、导入、导出触达 |
| `api-gateway` | 服务端 | 对客户端暴露统一接口，做鉴权与聚合 |
| `project-service` | 服务端 | 项目、作品、草稿、列表管理 |
| `asset-service` | 服务端 | 文件上传、转码、元信息、访问地址 |
| `processing-service` | 服务端 | AI 任务创建、状态查询、结果编排 |
| `export-service` | 服务端 | 导出任务、导出结果、分享资源 |
| `user-billing-service` | 服务端 | 用户、登录、会员、额度、订单状态 |
| `audio-engine` | 算法端 | 分析、修音、模板生成、微调渲染 |
| `ops-observe` | 支撑 | 埋点、监控、任务日志、异常看板 |

### 5.2 如果采用单仓

如果团队暂时不拆多仓，建议至少按以下目录边界落地：

```text
apps/mobile-app
services/api-gateway
services/project-service
services/asset-service
services/processing-service
services/export-service
services/user-billing-service
engines/audio-engine
packages/shared-schema
packages/shared-events
```

### 5.3 共享层建议

建议至少有两层共享定义：

1. `shared-schema`：接口字段、状态枚举、错误码
2. `shared-events`：埋点事件、任务事件、日志事件

---

## 6. 核心数据对象

### 6.1 对象总表

| 对象 | 作用 | 主负责人 |
|------|------|----------|
| `project` | 作品主对象 | 服务端 |
| `asset` | 原始和处理后文件对象 | 服务端 |
| `processing_task` | AI 处理任务对象 | 服务端 |
| `version_snapshot` | 模板与微调结果快照 | 服务端 / 算法端 |
| `export_job` | 导出任务对象 | 服务端 |
| `user_membership` | 用户权益对象 | 服务端 |

### 6.2 `project`

建议字段：

- `project_id`
- `user_id`
- `title`
- `project_status`
- `source_type`
- `has_backing_track`
- `current_template`
- `current_params`
- `cover_asset_id`
- `duration_ms`
- `created_at`
- `updated_at`

### 6.3 `asset`

建议字段：

- `asset_id`
- `project_id`
- `asset_type`
- `origin`
- `format`
- `sample_rate`
- `duration_ms`
- `size_bytes`
- `storage_key`
- `play_url`
- `download_url`

### 6.4 `processing_task`

建议字段：

- `task_id`
- `project_id`
- `task_type`
- `task_status`
- `progress`
- `recommended_template`
- `pitch_summary`
- `rhythm_summary`
- `noise_summary`
- `error_code`
- `error_message`
- `created_at`
- `updated_at`

### 6.5 `version_snapshot`

建议字段：

- `snapshot_id`
- `project_id`
- `template_name`
- `params`
- `preview_asset_id`
- `is_recommended`
- `is_latest`
- `created_at`

### 6.6 `export_job`

建议字段：

- `export_id`
- `project_id`
- `export_type`
- `quality_level`
- `preset_type`
- `export_status`
- `result_asset_id`
- `error_code`
- `error_message`
- `created_at`
- `updated_at`

### 6.7 `user_membership`

建议字段：

- `user_id`
- `user_type`
- `membership_type`
- `membership_expire_at`
- `free_export_quota`
- `used_export_quota`
- `last_purchase_at`

---

## 7. 接口对接清单

### 7.1 用户与登录

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `GET /v1/users/me` | 获取当前用户和会员状态 | App |
| `POST /v1/auth/login` | 登录 | App |
| `POST /v1/auth/guest/upgrade` | 游客转正式账号 | App |
| `GET /v1/billing/status` | 获取权益和额度 | App |

### 7.2 项目与作品

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `POST /v1/projects` | 创建项目 | App |
| `GET /v1/projects/{project_id}` | 获取项目详情 | App |
| `PATCH /v1/projects/{project_id}` | 更新标题、模板、参数等 | App |
| `GET /v1/projects` | 获取项目列表 | App |
| `POST /v1/projects/{project_id}/duplicate` | 复制项目 | App |
| `DELETE /v1/projects/{project_id}` | 删除项目 | App |

### 7.3 文件

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `POST /v1/assets/upload` | 上传人声/伴奏/录音文件 | App |
| `GET /v1/assets/{asset_id}` | 获取文件信息 | App |
| `GET /v1/assets/{asset_id}/play-url` | 获取试听地址 | App |
| `GET /v1/assets/{asset_id}/download-url` | 获取下载地址 | App |

### 7.4 AI 处理

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `POST /v1/process-tasks` | 创建 AI 处理任务 | App |
| `GET /v1/process-tasks/{task_id}` | 查询任务状态 | App |
| `POST /v1/process-tasks/{task_id}/retry` | 重试处理任务 | App |
| `GET /v1/projects/{project_id}/analysis` | 获取分析摘要和推荐模板 | App |

### 7.5 编辑页

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `GET /v1/projects/{project_id}/templates` | 获取模板列表和默认参数 | App |
| `POST /v1/projects/{project_id}/switch-template` | 切换模板 | App |
| `POST /v1/projects/{project_id}/render-preview` | 提交微调参数并生成试听结果 | App |
| `POST /v1/projects/{project_id}/save` | 保存编辑结果 | App |

### 7.6 导出

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `POST /v1/exports` | 创建导出任务 | App |
| `GET /v1/exports/{export_id}` | 查询导出状态 | App |
| `GET /v1/exports/{export_id}/result` | 获取导出结果 | App |

### 7.7 订阅与支付

| 接口 | 说明 | 调用端 |
|------|------|--------|
| `GET /v1/billing/plans` | 获取套餐列表 | App |
| `POST /v1/billing/orders` | 创建订单 | App |
| `GET /v1/billing/orders/{order_id}` | 查询订单状态 | App |
| `POST /v1/billing/restore` | 恢复购买 | App |

---

## 8. 状态流转

### 8.1 项目状态

建议状态枚举：

- `draft`
- `input_ready`
- `processing`
- `editable`
- `exporting`
- `exported`
- `failed`

推荐流转：

`draft` → `input_ready` → `processing` → `editable` → `exporting` → `exported`

异常回退：

- 处理失败：回到 `input_ready` 或 `failed`
- 导出失败：回到 `editable`

### 8.2 AI 处理任务状态

建议状态枚举：

- `queued`
- `running`
- `succeeded`
- `failed`
- `cancelled`

客户端表现：

- `queued/running`：展示处理中步骤
- `succeeded`：跳转编辑页
- `failed`：提示重试或返回

### 8.3 导出任务状态

建议状态枚举：

- `created`
- `rendering`
- `succeeded`
- `failed`

客户端表现：

- `created/rendering`：导出中
- `succeeded`：成功浮层
- `failed`：重试或回编辑页

---

## 9. 错误码与统一处理

### 9.1 错误码分层

建议统一为 5 类：

1. 成功类
2. 参数错误类
3. 权限错误类
4. 处理失败类
5. 系统错误类

### 9.2 推荐错误码

| 错误码 | 含义 | 前端表现 |
|--------|------|----------|
| `OK` | 成功 | 正常流转 |
| `INVALID_FILE_FORMAT` | 文件格式不支持 | toast |
| `FILE_TOO_LARGE` | 文件过大 | toast |
| `INVALID_PARAMS` | 参数超范围 | 就地报错 |
| `LOGIN_REQUIRED` | 需要登录 | 登录浮层 |
| `MEMBERSHIP_REQUIRED` | 需要会员权益 | 订阅浮层 |
| `FREE_QUOTA_EXHAUSTED` | 免费额度用尽 | 订阅浮层 |
| `PROCESSING_FAILED` | AI 处理失败 | 失败页 + 重试 |
| `PREVIEW_RENDER_FAILED` | 试听渲染失败 | 回退旧结果 |
| `EXPORT_FAILED` | 导出失败 | 重试或返回编辑 |
| `NETWORK_ERROR` | 网络异常 | 稍后重试 |
| `INTERNAL_ERROR` | 服务内部错误 | 统一错误提示 |

---

## 10. 联调顺序

推荐联调按主链路推进，不按团队空闲顺序推进：

1. 用户登录态和项目创建
2. 文件上传
3. AI 任务创建和状态回传
4. 编辑页模板和试听资源
5. 编辑页参数保存
6. 导出任务和导出结果
7. 作品列表与项目操作
8. 会员与额度校验
9. 埋点和监控补齐

联调原则：

- 每一轮只解决一段链路
- 不要同时联调多个失败点
- 接口和错误码先收敛，再做页面 polish

---

## 11. 排期建议

### 11.1 迭代建议

| 迭代 | 目标 | 对应项目 |
|------|------|----------|
| Iteration 1 | 打通主链路骨架 | PJT-01 |
| Iteration 2 | 打通输入和 AI 处理 | PJT-02 |
| Iteration 3 | 完成编辑页可用版本 | PJT-03 |
| Iteration 4 | 完成导出和订阅闭环 | PJT-04 |
| Iteration 5 | 补齐作品管理、埋点和稳定性 | PJT-05 |

### 11.2 并行建议

可并行的工作：

- 用户端 App 页面开发与服务端接口定义
- 算法端结果格式定义与服务端任务编排
- 数据埋点设计与客户端事件接入

不建议并行过深的工作：

- 编辑页最终交互和算法结果格式大改
- 订阅逻辑和导出权益逻辑各自独立实现

---

## 12. 测试与验收

### 12.1 冒烟清单

1. 新用户首次进入首页
2. 游客完成录歌并进入编辑页
3. 导入清唱进入编辑页
4. 模板切换成功
5. 滑杆调整后试听结果更新
6. 标准音质导出成功
7. 免费用户点击高清音质触发订阅

### 12.2 异常清单

1. 上传格式不支持
2. 上传中断
3. 处理失败
4. 试听渲染失败
5. 导出失败
6. 免费额度耗尽
7. 登录态失效

### 12.3 体验清单

1. 模板切换等待是否过长
2. A/B 切换是否平滑
3. 导出成功后的落点是否明确
4. 订阅拦截是否过重

---

## 13. 本文之后还需要补的文档

当前已补齐：

1. 《接口字段冻结版》：`docs/PRD_API_Freeze.md`
2. 《测试用例与联调清单》：`docs/PRD_Test_Integration.md`
3. 《支付与会员边界补充说明》：`docs/PRD_Billing_Membership.md`

接下来建议继续补：

1. 《提测与发布检查清单》
2. 《埋点字段与看板口径说明》

如果团队已经决定立即开发，下一步应优先补第 1 份。
