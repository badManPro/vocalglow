# AI 唱歌修音产品 埋点字段与看板口径说明 v0.1

## 1. 文档定位

本文件用于统一 MVP 阶段的事件命名、公共字段、关键事件、漏斗口径和看板定义。

适用对象：

- 产品
- App
- API
- 数据
- 测试

关联文档：

- 主 PRD：`docs/PRD.md`
- 研发对接版：`docs/PRD_RnD.md`
- 接口字段冻结版：`docs/PRD_API_Freeze.md`
- 测试用例与联调清单：`docs/PRD_Test_Integration.md`
- 支付与会员边界补充说明：`docs/PRD_Billing_Membership.md`

---

## 2. 设计原则

1. 事件名统一使用 `snake_case`。
2. 事件只记录业务事实，不在客户端拼接推断结果。
3. 同一个业务动作只保留一个“最终成功事件”和一个“最终失败事件”。
4. 失败事件必须带 `error_code`、`project_id`、`request_id`。
5. 看板口径以服务端可校验事实为准，客户端事件主要用于行为补充。

---

## 3. 公共字段

### 3.1 全量事件必带字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `event_time` | string | ISO 8601 UTC |
| `user_id` | string | 游客可为空字符串，但要保留设备侧匿名标识 |
| `user_type` | string | `guest` / `registered` |
| `membership_type` | string | `free` / `pro` |
| `request_id` | string | 若来自接口调用则透传 |
| `platform` | string | `ios` / `android` |
| `app_version` | string | 客户端版本号 |
| `network_type` | string | Wi-Fi / cellular / unknown |

### 3.2 业务事件按需携带字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `project_id` | string | 项目维度事件必带 |
| `source_type` | string | `record` / `import_vocal` / `import_vocal_with_backing` |
| `task_id` | string | AI 任务事件携带 |
| `snapshot_id` | string | 编辑与导出事件携带 |
| `export_id` | string | 导出事件携带 |
| `template_name` | string | 模板切换、导出、保存事件携带 |
| `quality_level` | string | 导出与 paywall 事件携带 |
| `error_code` | string | 失败事件携带 |
| `entry_page` | string | paywall、登录、导出页等回跳事件携带 |

---

## 4. 核心事件清单

### 4.1 激活与项目创建

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `app_home_viewed` | 用户进入首页 | `user_type`, `membership_type` |
| `project_created` | `POST /v1/projects` 成功 | `project_id`, `source_type` |
| `project_create_failed` | 创建项目失败 | `error_code`, `request_id` |

### 4.2 输入与上传

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `record_started` | 用户点击开始录制 | `project_id` |
| `record_completed` | 录制完成并保存草稿 | `project_id`, `duration_ms` |
| `asset_upload_started` | 上传开始 | `project_id`, `asset_type` |
| `asset_upload_succeeded` | 上传成功 | `project_id`, `asset_type`, `source_type` |
| `asset_upload_failed` | 上传失败 | `project_id`, `asset_type`, `error_code`, `request_id` |

### 4.3 AI 处理

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `processing_started` | 创建 AI 任务成功 | `project_id`, `task_id` |
| `processing_succeeded` | 处理成功并可进入编辑页 | `project_id`, `task_id`, `template_name` |
| `processing_failed` | 处理失败 | `project_id`, `task_id`, `error_code`, `request_id` |

### 4.4 编辑与保存

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `editor_viewed` | 编辑页首次展示 | `project_id`, `snapshot_id`, `template_name` |
| `template_switched` | 模板切换成功 | `project_id`, `snapshot_id`, `template_name` |
| `preview_render_succeeded` | 微调试听生成成功 | `project_id`, `snapshot_id`, `template_name` |
| `preview_render_failed` | 微调试听生成失败 | `project_id`, `snapshot_id`, `error_code`, `request_id` |
| `project_saved` | 自动保存或主动保存成功 | `project_id`, `snapshot_id`, `template_name` |

### 4.5 导出与分享

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `export_started` | 创建导出任务成功 | `project_id`, `snapshot_id`, `export_id`, `quality_level`, `export_type` |
| `export_succeeded` | 导出结果可获取 | `project_id`, `snapshot_id`, `export_id`, `quality_level`, `export_type` |
| `export_failed` | 导出失败 | `project_id`, `snapshot_id`, `export_id`, `error_code`, `request_id` |
| `share_invoked` | 用户点击系统分享 | `project_id`, `export_id` |

### 4.6 权益与支付

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `paywall_shown` | 展示会员拦截 | `project_id`, `entry_page`, `quality_level` |
| `order_created` | 创建订单成功 | `project_id`, `entry_page`, `plan_type` |
| `order_paid` | 订单支付成功 | `project_id`, `entry_page`, `plan_type` |
| `order_failed` | 订单失败或取消 | `project_id`, `entry_page`, `error_code` |
| `purchase_restored` | 恢复购买成功 | `entry_page` |

### 4.7 作品管理与稳定性

| 事件名 | 触发时机 | 必带字段 |
|--------|----------|----------|
| `project_list_viewed` | 我的作品页展示 | `user_type`, `membership_type` |
| `project_duplicated` | 复制作品成功 | `project_id` |
| `project_deleted` | 删除作品成功 | `project_id` |
| `draft_restored` | 崩溃或退出后恢复草稿 | `project_id` |

---

## 5. 核心漏斗定义

### 5.1 激活漏斗

口径：

1. `app_home_viewed`
2. `project_created`
3. `asset_upload_succeeded` 或 `record_completed`
4. `processing_succeeded`
5. `export_succeeded`

核心指标：

- 首个作品导出率 = `首次 export_succeeded 用户数 / 首次 app_home_viewed 用户数`
- 新用户进入编辑页比例 = `processing_succeeded 用户数 / project_created 用户数`

### 5.2 编辑完成漏斗

口径：

1. `editor_viewed`
2. `template_switched` 或 `preview_render_succeeded`
3. `project_saved`
4. `export_started`

核心指标：

- 模板切换使用率
- 编辑后导出转化率

### 5.3 支付转化漏斗

口径：

1. `paywall_shown`
2. `order_created`
3. `order_paid`
4. `export_succeeded` with `quality_level=hd`

核心指标：

- paywall 到下单转化率
- 下单到支付成功率
- 支付成功后高清导出完成率

### 5.4 稳定性漏斗

口径：

1. `asset_upload_failed`
2. `processing_failed`
3. `preview_render_failed`
4. `export_failed`

核心指标：

- 各链路失败率
- 各错误码分布
- 各平台失败率差异

---

## 6. 看板分层

### 6.1 产品总览看板

展示：

- DAU
- 项目创建数
- 处理成功率
- 首个作品导出率
- Pro 转化率

### 6.2 创作链路看板

展示：

- 录音开始率
- 上传成功率
- 处理成功率
- 编辑页进入率
- 导出成功率

### 6.3 支付与权益看板

展示：

- paywall 展示次数
- 免费额度耗尽次数
- 高清导出拦截次数
- 订单创建数
- 订单支付成功数
- 恢复购买成功数

### 6.4 稳定性看板

展示：

- `INVALID_FILE_FORMAT` 分布
- `FILE_TOO_LARGE` 分布
- `PROCESSING_FAILED` 分布
- `PREVIEW_RENDER_FAILED` 分布
- `EXPORT_FAILED` 分布
- 登录失效与额度耗尽分布

---

## 7. 验证要求

1. 所有失败事件必须能和接口日志通过 `request_id` 对齐。
2. 同一个业务动作不得重复上报多个“成功事件”。
3. 订单成功后必须同时看到 `order_paid` 和后续权益刷新结果。
4. 六条主验收场景和六条异常场景至少各跑一轮埋点校验。
5. 看板统计口径变更时，必须同步更新本文件和测试文档。
