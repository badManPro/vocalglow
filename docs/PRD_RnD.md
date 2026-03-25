# AI 唱歌修音产品 研发对接版 PRD v0.2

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

提测与发布检查清单见 [docs/PRD_Release_Checklist.md](/Users/casper/Documents/try/vocalglow/docs/PRD_Release_Checklist.md)。

埋点字段与看板口径说明见 [docs/PRD_Tracking_Dashboard.md](/Users/casper/Documents/try/vocalglow/docs/PRD_Tracking_Dashboard.md)。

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

### 2.3 执行包口径

从本版开始，MVP 执行层统一按以下口径维护：

1. `docs/PRD.md` 只维护产品目标、范围、页面和体验原则
2. `docs/PRD_RnD.md` 负责交付项目、工程项目、排期、依赖和发布门槛
3. `docs/PRD_API_Freeze.md` 是接口、字段、状态和错误码的唯一协议基线
4. `docs/PRD_Test_Integration.md` 负责联调阶段、测试样本和回归执行
5. `docs/PRD_Billing_Membership.md` 负责会员、额度、购买和 paywall 回退规则
6. `docs/PRD_Release_Checklist.md` 负责提测和上线前最后一轮门槛检查
7. `docs/PRD_Tracking_Dashboard.md` 负责埋点字段、漏斗口径和看板定义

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

## 4. 按交付项目拆分

### 4.1 项目拆分总表

| 项目 | 项目目标 | 主责 | 时间窗口 | 发布阻塞级别 |
|------|----------|------|----------|--------------|
| PJT-01 工程基线与主链路骨架 | 建起可跑的创作主链路骨架 | App + API + QA | 2026-03-26 ~ 2026-04-03 | P0 |
| PJT-02 音频输入与 AI 处理链路 | 打通录音/导入到 AI 处理结果 | App + API + AI | 2026-04-01 ~ 2026-04-15 | P0 |
| PJT-03 编辑试听与参数保存 | 打通模板切换、微调、自动保存 | App + API + AI | 2026-04-13 ~ 2026-04-24 | P0 |
| PJT-04 导出、分享与订阅 | 打通导出闭环和基础变现 | App + API + AI + QA/Data | 2026-04-20 ~ 2026-05-01 | P0 |
| PJT-05 作品管理、埋点与稳定性 | 提升复用、可观测和灰度能力 | App + API + QA/Data | 2026-04-27 ~ 2026-05-08 | P1 |

### 4.2 执行原则

1. `PJT-01 ~ PJT-04` 构成 MVP 首发主路径，任何一个未完成都阻塞外部提测。
2. `PJT-05` 不单独决定是否立项，但必须在发布加固期前补齐埋点、列表复用和异常定位能力。
3. `2026-05-11 ~ 2026-05-15` 固定为发布加固窗口，只允许联调、回归、修缺陷和发布检查，不再扩新功能。
4. `admin` 和 `web` 只作为并行支持项目，不反向要求 App 主流程改范围。

### 4.3 PJT-01 工程基线与主链路骨架

- 目标：先把“首页 → 输入 → 处理 → 编辑 → 导出”主链路骨架跑通。
- 主责：App 负责页面骨架、路由、全局错误提示和游客/登录态切换；API 负责用户信息、项目创建、上传占位、任务占位；QA 负责首轮冒烟路径和环境可用性检查。
- 依赖：主 PRD 页面范围冻结、`GET /v1/users/me` 与 `POST /v1/projects` 可调用、Dev 环境可访问。
- 入口条件：页面路由图确认、用户状态模型确认、占位接口可返回合法 ID。
- 范围：首页、录歌页、处理中页、编辑页、导出页的空骨架；游客与正式用户切换；项目 ID、任务 ID 在主链路贯通；首批埋点 SDK 接入框架。
- 并行关系：App 页面骨架与 API 占位接口可并行；QA 可在占位数据稳定后先写冒烟脚本。
- 退出验收：游客和注册用户都能无人工改 Mock 走通骨架链路；页面跳转稳定；项目与任务 ID 可在链路内追踪。
- 风险与回退：若真实上传和处理尚未就绪，可暂时保留占位返回，但 ID 规则和状态流转必须与正式接口一致，避免二次返工。

### 4.4 PJT-02 音频输入与 AI 处理链路

- 目标：把“录音/导入”稳定转成“可进入编辑页的处理结果”。
- 主责：App 负责录音、导入、伴奏上传、处理中页和缓存恢复；API 负责文件上传、任务创建、任务轮询和处理中间结果持久化；AI 负责输入标准化、有效性判断、基础分析、基础修音和推荐模板输出。
- 依赖：PJT-01 完成；样本音频 `A01 ~ A05` 准备完成；`POST /v1/assets/upload`、`POST /v1/process-tasks`、`GET /v1/process-tasks/{task_id}` 可调通。
- 入口条件：上传链路已可返回真实 `asset_id`；AI 输入输出字段与错误码对齐；`2026-03-31` 前冻结上传大小上限和预览/导出超时口径。
- 范围：麦克风录音、本地人声导入、伴奏导入、音频标准化、处理中页、失败重试路径、推荐模板与分析摘要回传。
- 并行关系：App 的录音与导入能力可和 API 上传链路并行；AI 的输出格式定义可和 processing-service 编排并行。
- 退出验收：录音链路和导入链路都能稳定进入编辑页；处理失败能给出明确错误和重试；处理状态轮询无卡死。
- 风险与回退：若多模板输出暂时不稳定，可先返回固定推荐模板和一个可编辑结果；若输入质量判定失败，必须保留用户项目并回到可重新上传状态。

### 4.5 PJT-03 编辑试听与参数保存

- 目标：把编辑页做成首版真正可用的核心页面。
- 主责：App 负责编辑页 UI、播放器中台、滑杆状态反馈、自动保存和重进恢复；API 负责模板列表、模板切换、微调提交、保存接口；AI 负责模板结果切换、微调渲染和失败回退。
- 依赖：PJT-02 完成；试听资源地址稳定；模板和参数字段冻结；编辑页状态机与 `snapshot` 对象一致。
- 入口条件：至少存在一个可编辑的真实项目；`GET /v1/projects/{project_id}/templates` 和 `POST /v1/projects/{project_id}/render-preview` 可返回真实试听资源。
- 范围：原声/修后 A/B、4 个模板切换、5 个滑杆微调、播放器控制、自动保存、离开确认、重进恢复、再次处理入口。
- 并行关系：App 编辑器交互可和 AI 预览渲染优化并行，但模板结果格式不允许中途大改。
- 退出验收：同一作品可稳定做 A/B 对比；模板切换与滑杆调参都能生成新试听结果；自动保存和重进恢复不丢状态。
- 风险与回退：若预览渲染失败，前端必须保留上一个可播结果并提示重试；若模板切换等待较长，必须展示阻塞态并禁止重复提交。

### 4.6 PJT-04 导出、分享与订阅

- 目标：让用户从满意结果顺畅走到拿到成品，并完成基础转化。
- 主责：App 负责导出页、导出进度、成功浮层、系统分享、订阅拦截；API 负责导出任务、下载地址、会员与额度判断、购买结果同步；AI 负责标准/高清导出渲染；QA/Data 负责导出漏斗、转化链路和权益回归。
- 依赖：PJT-03 完成；会员和额度规则以 `docs/PRD_Billing_Membership.md` 为准；导出任务链路已联通；`2026-04-17` 前冻结 `purchase_channel`、`payment_payload` 和购买回跳规则。
- 入口条件：标准音质导出可用；`membership_summary`、订单状态查询和恢复购买链路可联调；导出失败错误码已收敛。
- 范围：标准/高清导出、导出轮询、成功浮层、本地保存、系统分享、免费额度判断、Pro 拦截、购买结果同步、恢复购买。
- 并行关系：导出渲染与 paywall UI 可并行；但权益判断必须统一收口在服务端，不允许各端独立放行。
- 退出验收：免费用户和 Pro 用户都能按正确权益完成导出或被正确拦截；导出失败可重试；购买成功能回到原页面原状态继续导出。
- 风险与回退：若高清导出渲染未就绪，可先保留前端轻拦截和服务端硬拦截，不允许假成功；若订单同步延迟，必须通过订单轮询和 `membership_summary` 刷新补偿。

### 4.7 PJT-05 作品管理、埋点与稳定性

- 目标：让产品可复用、可观测、可灰度。
- 主责：App 负责作品列表、项目操作弹窗、崩溃恢复提示；API 负责列表、重命名、删除、复制、日志聚合和异常统计；QA/Data 负责看板、错误码分布、回归用例和稳定性门槛。
- 依赖：PJT-01 ~ PJT-04 主链路稳定；埋点字段与看板口径已经在 `docs/PRD_Tracking_Dashboard.md` 冻结；错误码字典稳定。
- 入口条件：`GET /v1/projects` 及项目操作接口可联调；核心漏斗事件已完成首轮接入。
- 范围：我的作品列表、重命名/删除/复制、继续编辑/再次导出、崩溃恢复、事件补齐、异常监控、日志查找、回归基线。
- 并行关系：作品管理与埋点补齐可并行；异常看板可在日志透传完成后独立建设。
- 退出验收：用户可以重复使用已有作品；关键链路有埋点和监控；任何主链路异常都能定位到端、项目和请求。
- 风险与回退：若完整崩溃恢复无法按期完成，至少保证本地草稿恢复和“重新进入上次项目”的提示能力；不得出现作品入口缺失。

---

## 5. 工程/仓库项目层

### 5.1 工程项目总表

| 工程项目 | 主要承接交付项目 | 核心职责 | 启动时点 | 是否阻塞首发 |
|----------|------------------|----------|----------|--------------|
| `singpolish-app` | PJT-01 ~ PJT-05 | 用户流程、录音、播放、导入、编辑、导出触达、本地草稿恢复 | 即刻启动 | 是 |
| `singpolish-api` | PJT-01 ~ PJT-05 | 统一接口、项目编排、资产、任务、导出、会员和额度判断 | 即刻启动 | 是 |
| `singpolish-ai` | PJT-02 ~ PJT-04 | 输入标准化、基础修音、模板、微调预览、导出渲染 | 即刻启动 | 是 |
| `singpolish-admin` | Phase 2 | 用户查询、订单查询、任务排查、模板查看、人工重试 | 2026-05-01 后 | 否 |
| `singpolish-web` | Phase 2 | Landing、定价、FAQ、下载入口、深链承接 | 2026-04-13 后 | 否 |

### 5.2 `singpolish-app`

- 承接范围：全部用户态流程，覆盖首页、录歌、导入、处理中、编辑、导出、作品管理、会员拦截。
- 必做公共能力：音频播放控制中台、上传下载状态管理、页面状态恢复、权限申请、全局错误提示、本地草稿缓存。
- 与其他项目的接口边界：只依赖 `docs/PRD_API_Freeze.md` 的正式接口和 `docs/PRD_Tracking_Dashboard.md` 的事件定义，不自行扩展本地协议。

### 5.3 `singpolish-api`

- 本轮不建议在 MVP 前强拆独立仓，默认采用单仓多服务边界，先稳定内部职责和共享协议。
- 服务划分建议：

| 内部服务 | 责任 |
|----------|------|
| `api-gateway` | 对客户端暴露统一接口，做鉴权、聚合和请求跟踪 |
| `project-service` | 项目、作品、草稿、列表管理 |
| `asset-service` | 文件上传、转码、元信息、访问地址 |
| `processing-service` | AI 任务创建、状态查询、结果编排 |
| `export-service` | 导出任务、导出结果、分享资源 |
| `user-billing-service` | 用户、登录、会员、额度、订单状态 |
| `ops-observe` | 埋点、监控、任务日志、异常看板 |

- 服务端约束：权限判断统一收口；接口字段、状态枚举、错误码统一来自 `shared-schema`；埋点和任务日志统一来自 `shared-events`。

### 5.4 `singpolish-ai`

- 承接范围：只覆盖 `PJT-02 ~ PJT-04` 的基础处理、模板切换、微调预览和导出渲染。
- 本轮不引入：和声、视频导出、声线训练、开放式风格迁移。
- 对外契约：返回分析摘要、推荐模板、处理结果、试听结果、失败原因和渲染错误码；不把内部模型结构暴露给 App。

### 5.5 `singpolish-admin` 与 `singpolish-web`

- `singpolish-admin`：定义为 Phase 2 支撑项目，只解决用户/订单/任务排查和模板配置查看，不阻塞 MVP 发布。
- `singpolish-web`：定义为 Phase 2 增长项目，只做落地页、定价、FAQ、下载入口和深链承接，不承载核心创作能力。
- 共同原则：可以独立部署，但在 MVP 阶段不要求先独立代码仓；若人力不足，优先级永远排在 `PJT-01 ~ PJT-05` 之后。

### 5.6 单仓目录建议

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

### 5.7 共享层建议

建议至少有两层共享定义：

1. `shared-schema`：接口字段、状态枚举、错误码、状态流转说明。
2. `shared-events`：埋点事件、任务事件、日志事件、看板指标口径。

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

### 11.1 里程碑时间线

| 日期 | 里程碑 | 说明 |
|------|--------|------|
| 2026-03-31 | 技术默认值冻结 | 冻结上传大小上限、默认导出格式、预览/导出超时口径 |
| 2026-04-03 | PJT-01 退出 | 主链路骨架、游客/登录态和 ID 贯通完成 |
| 2026-04-15 | PJT-02 退出 | 录音/导入到编辑页链路稳定可用 |
| 2026-04-17 | 支付关键项冻结 | 冻结 `purchase_channel`、`payment_payload`、购买回跳规则 |
| 2026-04-24 | PJT-03 退出 | 编辑试听、模板切换、参数保存完成 |
| 2026-05-01 | PJT-04 退出 | 导出、分享、订阅闭环完成 |
| 2026-05-08 | PJT-05 退出 | 作品管理、埋点与稳定性补齐 |
| 2026-05-11 ~ 2026-05-15 | 发布加固窗口 | 只做联调回归、发布检查、缺陷清零，不再扩功能 |

### 11.2 并行建议

可并行的工作：

- App 页面开发与 API 接口定义
- AI 结果格式定义与 processing-service 编排
- 埋点设计与 App/API 事件接入
- `singpolish-web` 的 Landing 和 FAQ 建设，但不得反向扩大 App 需求

不建议并行过深的工作：

- 编辑页最终交互与 AI 结果格式的大改同时进行
- 会员逻辑与导出权益由不同端各自实现
- 在 `PJT-01 ~ PJT-04` 未稳定前提前投入 `admin` 深建设

### 11.3 发布门槛

进入提测前，必须同时满足：

1. `PJT-01 ~ PJT-04` 全部退出，`PJT-05` 至少完成作品管理、核心埋点和异常监控。
2. 六条主验收场景全部通过，六条异常场景全部有统一错误码、前端提示和回退路径。
3. `docs/PRD_API_Freeze.md`、`docs/PRD_Billing_Membership.md`、`docs/PRD_Test_Integration.md`、`docs/PRD_Release_Checklist.md` 无相互冲突。
4. 导出、购买、恢复购买、免费额度消耗的关键日志可查。
5. 不存在 P0 级阻塞缺陷和未解释的状态流转断点。

---

## 12. 测试与验收

### 12.1 主验收场景

1. 游客录歌并导出标准音质作品。
2. 注册用户导入清唱并导出标准音质作品。
3. 注册用户导入人声 + 伴奏并导出完整作品。
4. 编辑页完成模板切换与原声/修后 A/B 对比。
5. 编辑页完成参数微调、自动保存并在重进后恢复状态。
6. 免费用户触发高清导出拦截，购买成功后回到原页面继续导出。

### 12.2 必测异常场景

1. 上传格式不支持。
2. 上传文件超过大小限制。
3. AI 处理失败。
4. 试听渲染失败。
5. 导出失败。
6. 登录态失效或免费额度耗尽。

### 12.3 体验清单

1. 模板切换等待是否过长
2. A/B 切换是否平滑
3. 导出成功后的落点是否明确
4. 订阅拦截是否过重

---

## 13. 本文之后还需要补的文档

当前执行包已补齐：

1. 《接口字段冻结版》：`docs/PRD_API_Freeze.md`
2. 《测试用例与联调清单》：`docs/PRD_Test_Integration.md`
3. 《支付与会员边界补充说明》：`docs/PRD_Billing_Membership.md`
4. 《提测与发布检查清单》：`docs/PRD_Release_Checklist.md`
5. 《埋点字段与看板口径说明》：`docs/PRD_Tracking_Dashboard.md`

如果进入下一阶段，再按需要补以下专项文档：

1. `singpolish-admin` Phase 2 专项需求说明
2. `singpolish-web` 增长站点信息架构与转化路径说明
3. 运营模板配置和灰度策略说明
