# AI 唱歌修音产品 接口字段冻结版 v0.2（待评审）

## 1. 文档定位

本文件用于冻结 MVP 阶段的接口层约定，重点覆盖：

1. 通用协议约定
2. 共享对象定义
3. 状态枚举
4. 错误码
5. 请求与响应字段

本文不是最终技术设计说明，也不是数据库设计文档。  
它的目标是让用户端 App、服务端、算法端在实现前先对齐同一套数据形状。

关联文档：

- 主 PRD：`docs/PRD.md`
- 研发对接版：`docs/PRD_RnD.md`

---

## 2. 冻结范围

### 2.1 本轮冻结的内容

- HTTP 接口路径
- JSON 字段命名
- 核心对象字段
- 状态枚举
- 核心错误码
- 主链路请求与响应结构

### 2.2 本轮不冻结的内容

- 数据库表结构
- 服务内部模块边界
- 算法内部模型输入输出细节
- 音频编解码具体参数
- 第三方支付回调原始字段
- CDN / 存储实现细节

### 2.3 冻结原则

1. 优先冻结主链路，不冻结边缘功能
2. 优先冻结字段形状，不冻结内部实现
3. 能复用共享对象的，不新增重复结构
4. 暂时拿不准的内容，显式标记“待定”

---

## 3. 通用约定

### 3.1 协议与格式

- 协议：HTTP
- 数据格式：JSON
- 字段命名：`snake_case`
- 字符编码：UTF-8
- 时间格式：ISO 8601 UTC，例如 `2026-03-20T08:00:00Z`
- 时长单位：毫秒，字段后缀使用 `_ms`
- 文件大小单位：字节，字段后缀使用 `_bytes`
- 进度范围：`0` 到 `100`

### 3.2 ID 约定

本版统一把所有主键 ID 视为字符串。

示例：

- `user_id`
- `project_id`
- `asset_id`
- `task_id`
- `snapshot_id`
- `export_id`
- `order_id`

说明：

- 本文不冻结 UUID、雪花算法或数据库自增策略
- 对客户端来说，所有 ID 一律按字符串处理

### 3.3 通用响应包

成功响应：

```json
{
  "request_id": "req_01HXYZ",
  "code": "OK",
  "message": "success",
  "data": {}
}
```

失败响应：

```json
{
  "request_id": "req_01HXYZ",
  "code": "INVALID_PARAMS",
  "message": "title cannot be empty",
  "data": null
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `request_id` | string | 是 | 请求追踪 ID |
| `code` | string | 是 | 业务码 |
| `message` | string | 是 | 面向排查的简短描述 |
| `data` | object/null | 是 | 业务数据 |

### 3.4 分页结构

列表接口统一使用以下分页结构：

```json
{
  "list": [],
  "page": 1,
  "page_size": 20,
  "total": 100,
  "has_more": true
}
```

### 3.5 默认限制与超时

本轮直接冻结以下技术默认值：

- 单文件上传大小上限：`100 MB`
- 试听渲染超时口径：`30s`，超时统一返回 `PREVIEW_RENDER_FAILED`
- 导出渲染超时口径：`300s`，超时统一返回 `EXPORT_FAILED`
- 导出结果默认文件格式：`m4a`

---

## 4. 状态枚举冻结

### 4.1 用户与权益

| 枚举 | 可选值 |
|------|--------|
| `user_type` | `guest` `registered` |
| `membership_type` | `free` `pro` |

### 4.2 项目来源与状态

| 枚举 | 可选值 |
|------|--------|
| `source_type` | `record` `import_vocal` `import_vocal_with_backing` |
| `project_status` | `draft` `input_ready` `processing` `editable` `exporting` `exported` `failed` |

### 4.3 文件类型

| 枚举 | 可选值 |
|------|--------|
| `asset_type` | `raw_vocal` `backing_track` `processed_preview` `export_audio` |
| `asset_origin` | `app_record` `local_upload` `system_render` |

### 4.4 AI 任务

| 枚举 | 可选值 |
|------|--------|
| `task_type` | `initial_process` `reprocess` |
| `task_status` | `queued` `running` `succeeded` `failed` `cancelled` |

### 4.5 编辑与模板

| 枚举 | 可选值 |
|------|--------|
| `template_name` | `natural` `pop` `lyrical` `live` |
| `version_type` | `raw` `processed` |

### 4.6 导出

| 枚举 | 可选值 |
|------|--------|
| `export_type` | `vocal_only` `vocal_with_backing` |
| `quality_level` | `standard` `hd` |
| `preset_type` | `short_video` `social_share` `local_save` |
| `export_status` | `created` `rendering` `succeeded` `failed` |

### 4.7 支付

| 枚举 | 可选值 |
|------|--------|
| `plan_type` | `monthly` `yearly` |
| `order_status` | `created` `pending` `paid` `failed` `cancelled` |

---

## 5. 错误码冻结

### 5.1 成功类

- `OK`

### 5.2 参数错误类

- `INVALID_PARAMS`
- `INVALID_FILE_FORMAT`
- `FILE_TOO_LARGE`
- `PROJECT_NOT_FOUND`
- `ASSET_NOT_FOUND`
- `TASK_NOT_FOUND`
- `EXPORT_NOT_FOUND`

### 5.3 权限错误类

- `LOGIN_REQUIRED`
- `MEMBERSHIP_REQUIRED`
- `FREE_QUOTA_EXHAUSTED`
- `PERMISSION_DENIED`

### 5.4 处理错误类

- `PROCESSING_FAILED`
- `PREVIEW_RENDER_FAILED`
- `EXPORT_FAILED`
- `UNSUPPORTED_AUDIO_CONTENT`

### 5.5 系统错误类

- `NETWORK_ERROR`
- `INTERNAL_ERROR`
- `SERVICE_UNAVAILABLE`

---

## 6. 共享对象冻结

### 6.1 `membership_summary`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `user_type` | string | 是 | `guest` / `registered` |
| `membership_type` | string | 是 | `free` / `pro` |
| `membership_expire_at` | string/null | 否 | Pro 到期时间 |
| `free_export_quota` | integer | 是 | 免费总额度 |
| `used_export_quota` | integer | 是 | 已使用额度 |

### 6.2 `params`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `tune_strength` | integer | 是 | 0-100 |
| `clarity` | integer | 是 | 0-100 |
| `space` | integer | 是 | 0-100 |
| `vocal_volume` | integer | 是 | 0-100 |
| `backing_volume` | integer | 是 | 0-100 |

### 6.3 `analysis_summary`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `recommended_template` | string | 是 | 推荐模板 |
| `pitch_summary` | string | 否 | 音高分析摘要 |
| `rhythm_summary` | string | 否 | 节奏分析摘要 |
| `noise_summary` | string | 否 | 噪声分析摘要 |
| `risk_tips` | string[] | 否 | 风险提示列表 |

### 6.4 `asset`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `asset_id` | string | 是 | 文件 ID |
| `project_id` | string | 是 | 归属项目 |
| `asset_type` | string | 是 | 文件类型 |
| `asset_origin` | string | 是 | 来源 |
| `format` | string | 是 | 文件格式，如 `wav` / `m4a` |
| `sample_rate` | integer | 否 | 采样率 |
| `duration_ms` | integer | 否 | 时长 |
| `size_bytes` | integer | 否 | 文件大小 |
| `play_url` | string/null | 否 | 试听地址 |
| `download_url` | string/null | 否 | 下载地址 |
| `created_at` | string | 是 | 创建时间 |

### 6.5 `processing_task`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `task_id` | string | 是 | 任务 ID |
| `project_id` | string | 是 | 关联项目 |
| `task_type` | string | 是 | `initial_process` / `reprocess` |
| `task_status` | string | 是 | 任务状态 |
| `progress` | integer | 是 | 0-100 |
| `analysis_summary` | object/null | 否 | 分析结果 |
| `error_code` | string/null | 否 | 错误码 |
| `error_message` | string/null | 否 | 错误描述 |
| `created_at` | string | 是 | 创建时间 |
| `updated_at` | string | 是 | 更新时间 |

### 6.6 `snapshot`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `snapshot_id` | string | 是 | 快照 ID |
| `project_id` | string | 是 | 归属项目 |
| `template_name` | string | 是 | 模板名 |
| `params` | object | 是 | 参数对象 |
| `preview_asset` | object | 是 | 试听文件对象 |
| `is_recommended` | boolean | 是 | 是否推荐模板 |
| `is_latest` | boolean | 是 | 是否当前最新 |
| `created_at` | string | 是 | 创建时间 |

### 6.7 `project_summary`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project_id` | string | 是 | 项目 ID |
| `title` | string | 是 | 作品标题 |
| `project_status` | string | 是 | 项目状态 |
| `source_type` | string | 是 | 项目来源 |
| `has_backing_track` | boolean | 是 | 是否有伴奏 |
| `current_template` | string/null | 否 | 当前模板 |
| `duration_ms` | integer | 否 | 时长 |
| `updated_at` | string | 是 | 更新时间 |

### 6.8 `project_detail`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project` | object | 是 | `project_summary` 扩展对象 |
| `raw_vocal_asset` | object/null | 否 | 原始人声 |
| `backing_track_asset` | object/null | 否 | 伴奏 |
| `analysis_summary` | object/null | 否 | 分析摘要 |
| `current_snapshot` | object/null | 否 | 当前编辑结果 |
| `latest_processing_task` | object/null | 否 | 最近处理任务 |

### 6.9 `export_job`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `export_id` | string | 是 | 导出任务 ID |
| `project_id` | string | 是 | 项目 ID |
| `export_type` | string | 是 | 导出内容类型 |
| `quality_level` | string | 是 | 音质 |
| `preset_type` | string | 是 | 用途预设 |
| `export_status` | string | 是 | 导出状态 |
| `result_asset` | object/null | 否 | 导出结果文件 |
| `error_code` | string/null | 否 | 错误码 |
| `error_message` | string/null | 否 | 错误描述 |
| `created_at` | string | 是 | 创建时间 |
| `updated_at` | string | 是 | 更新时间 |

### 6.10 `billing_plan`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `plan_id` | string | 是 | 套餐 ID |
| `plan_type` | string | 是 | 月付 / 年付 |
| `title` | string | 是 | 套餐标题 |
| `price_amount` | integer | 是 | 分为单位的价格 |
| `price_currency` | string | 是 | 货币，如 `CNY` |
| `benefits` | string[] | 是 | 权益列表 |

---

## 7. 接口冻结明细

### 7.1 `GET /v1/users/me`

用途：

- App 启动后获取当前用户和权益状态

请求参数：

- 无

响应 `data`：

```json
{
  "user_id": "user_001",
  "nickname": "Guest",
  "membership": {
    "user_type": "guest",
    "membership_type": "free",
    "membership_expire_at": null,
    "free_export_quota": 3,
    "used_export_quota": 1
  }
}
```

### 7.2 `POST /v1/auth/login`

用途：

- 正式登录

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `login_type` | string | 是 | `phone_code` `wechat` `apple` |
| `phone_number` | string | 条件必填 | 手机号登录时必填 |
| `verification_code` | string | 条件必填 | 手机号登录时必填 |
| `oauth_token` | string | 条件必填 | 第三方登录时必填 |

响应 `data`：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `access_token` | string | 是 | 访问令牌 |
| `refresh_token` | string | 否 | 刷新令牌 |
| `expires_in` | integer | 是 | 过期秒数 |
| `user_id` | string | 是 | 用户 ID |
| `membership` | object | 是 | `membership_summary` |

### 7.3 `POST /v1/auth/guest/upgrade`

用途：

- 把游客升级为正式账号，并绑定历史项目

请求体：

与 `POST /v1/auth/login` 保持一致。

响应 `data`：

- 与 `POST /v1/auth/login` 保持一致

### 7.4 `GET /v1/billing/status`

用途：

- 获取会员状态和剩余免费额度

请求参数：

- 无

响应 `data`：

- `membership_summary`

---

## 8. 项目接口

### 8.1 `POST /v1/projects`

用途：

- 创建项目

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `source_type` | string | 是 | `record` / `import_vocal` / `import_vocal_with_backing` |
| `title` | string | 否 | 默认可空，由系统自动生成 |
| `has_backing_track` | boolean | 是 | 是否预计有伴奏 |

响应 `data`：

- `project_summary`

### 8.2 `GET /v1/projects/{project_id}`

用途：

- 获取项目详情，进入编辑页和导出页时使用

响应 `data`：

- `project_detail`

### 8.3 `PATCH /v1/projects/{project_id}`

用途：

- 更新项目元信息

冻结说明：

- 本接口只用于更新元信息
- 模板切换和参数渲染不走本接口

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `title` | string | 否 | 作品标题 |

响应 `data`：

- `project_summary`

### 8.4 `GET /v1/projects`

用途：

- 获取作品列表

查询参数：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `page` | integer | 否 | 默认 `1` |
| `page_size` | integer | 否 | 默认 `20` |
| `project_status` | string | 否 | 按状态筛选 |

响应 `data`：

```json
{
  "list": [],
  "page": 1,
  "page_size": 20,
  "total": 0,
  "has_more": false
}
```

`list` 内元素类型为 `project_summary`。

### 8.5 `POST /v1/projects/{project_id}/duplicate`

用途：

- 复制项目生成一个新项目

请求体：

- 无

响应 `data`：

- `project_summary`

### 8.6 `DELETE /v1/projects/{project_id}`

用途：

- 删除项目

响应 `data`：

```json
{
  "deleted": true
}
```

---

## 9. 文件接口

### 9.1 `POST /v1/assets/upload`

用途：

- 上传录音文件、人声音频或伴奏

协议例外：

- 本接口使用 `multipart/form-data`
- 单文件大小超过 `100 MB` 时返回 `FILE_TOO_LARGE`

表单字段：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project_id` | string | 是 | 归属项目 |
| `asset_type` | string | 是 | `raw_vocal` / `backing_track` |
| `file` | binary | 是 | 文件内容 |

响应 `data`：

- `asset`

### 9.2 `GET /v1/assets/{asset_id}`

响应 `data`：

- `asset`

### 9.3 `GET /v1/assets/{asset_id}/play-url`

响应 `data`：

```json
{
  "asset_id": "asset_001",
  "play_url": "https://cdn.example.com/play/asset_001"
}
```

说明：

- 本版不提供客户端可选导出格式字段，`result_asset.format` 默认返回 `m4a`

### 9.4 `GET /v1/assets/{asset_id}/download-url`

响应 `data`：

```json
{
  "asset_id": "asset_001",
  "download_url": "https://cdn.example.com/download/asset_001"
}
```

---

## 10. AI 处理接口

### 10.1 `POST /v1/process-tasks`

用途：

- 创建 AI 处理任务

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project_id` | string | 是 | 项目 ID |
| `task_type` | string | 是 | `initial_process` / `reprocess` |
| `raw_vocal_asset_id` | string | 是 | 人声音频 |
| `backing_track_asset_id` | string | 否 | 伴奏 |

响应 `data`：

- `processing_task`

### 10.2 `GET /v1/process-tasks/{task_id}`

用途：

- 轮询任务状态

响应 `data`：

- `processing_task`

示例：

```json
{
  "task_id": "task_001",
  "project_id": "proj_001",
  "task_type": "initial_process",
  "task_status": "running",
  "progress": 60,
  "analysis_summary": null,
  "error_code": null,
  "error_message": null,
  "created_at": "2026-03-20T08:00:00Z",
  "updated_at": "2026-03-20T08:00:03Z"
}
```

### 10.3 `POST /v1/process-tasks/{task_id}/retry`

用途：

- 重新触发失败任务

请求体：

- 无

响应 `data`：

- `processing_task`

### 10.4 `GET /v1/projects/{project_id}/analysis`

用途：

- 获取分析摘要和推荐模板

响应 `data`：

- `analysis_summary`

---

## 11. 编辑接口

### 11.1 `GET /v1/projects/{project_id}/templates`

用途：

- 获取模板列表、默认参数和推荐状态

响应 `data`：

```json
{
  "current_template": "natural",
  "templates": [
    {
      "template_name": "natural",
      "display_name": "自然",
      "default_params": {
        "tune_strength": 45,
        "clarity": 50,
        "space": 35,
        "vocal_volume": 80,
        "backing_volume": 70
      },
      "is_recommended": true
    }
  ]
}
```

### 11.2 `POST /v1/projects/{project_id}/switch-template`

用途：

- 切换模板并返回新的试听结果

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `template_name` | string | 是 | 目标模板 |
| `play_position_ms` | integer | 否 | 当前播放头位置 |

响应 `data`：

- `snapshot`

### 11.3 `POST /v1/projects/{project_id}/render-preview`

用途：

- 提交微调参数并返回新的试听结果

冻结说明：

- 本版冻结为同步返回结果
- 若后续改为异步，需要另起版本评审

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `template_name` | string | 是 | 当前模板 |
| `params` | object | 是 | `params` |
| `play_position_ms` | integer | 否 | 当前播放头位置 |

响应 `data`：

- `snapshot`

### 11.4 `POST /v1/projects/{project_id}/save`

用途：

- 手动保存编辑结果

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `snapshot_id` | string | 是 | 当前快照 |
| `title` | string | 否 | 同步更新标题 |

响应 `data`：

- `project_detail`

---

## 12. 导出接口

### 12.1 `POST /v1/exports`

用途：

- 创建导出任务

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project_id` | string | 是 | 项目 ID |
| `snapshot_id` | string | 是 | 当前导出快照 |
| `export_type` | string | 是 | 导出内容类型 |
| `quality_level` | string | 是 | `standard` / `hd` |
| `preset_type` | string | 是 | 用途预设 |
| `title` | string | 是 | 导出标题 |

响应 `data`：

- `export_job`

### 12.2 `GET /v1/exports/{export_id}`

用途：

- 轮询导出状态

响应 `data`：

- `export_job`

### 12.3 `GET /v1/exports/{export_id}/result`

用途：

- 获取导出结果

响应 `data`：

```json
{
  "export_id": "exp_001",
  "result_asset": {
    "asset_id": "asset_999",
    "project_id": "proj_001",
    "asset_type": "export_audio",
    "asset_origin": "system_render",
    "format": "m4a",
    "sample_rate": 44100,
    "duration_ms": 183000,
    "size_bytes": 5021312,
    "play_url": "https://cdn.example.com/play/asset_999",
    "download_url": "https://cdn.example.com/download/asset_999",
    "created_at": "2026-03-20T08:10:00Z"
  }
}
```

---

## 13. 支付与订阅接口

### 13.1 `GET /v1/billing/plans`

响应 `data`：

```json
{
  "plans": [
    {
      "plan_id": "plan_monthly",
      "plan_type": "monthly",
      "title": "Pro 月付",
      "price_amount": 3000,
      "price_currency": "CNY",
      "benefits": [
        "高清音质",
        "无限导出",
        "全模板解锁"
      ]
    }
  ]
}
```

### 13.2 `POST /v1/billing/orders`

用途：

- 创建购买订单

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `plan_id` | string | 是 | 套餐 ID |
| `purchase_channel` | string | 是 | `apple_iap` / `wechat_pay`，本版待定 |

响应 `data`：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `order_id` | string | 是 | 订单 ID |
| `order_status` | string | 是 | 初始状态 |
| `payment_payload` | object | 否 | 支付拉起参数，结构待支付渠道确定 |

### 13.3 `GET /v1/billing/orders/{order_id}`

响应 `data`：

```json
{
  "order_id": "order_001",
  "order_status": "paid"
}
```

### 13.4 `POST /v1/billing/restore`

用途：

- 恢复购买

请求体：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `purchase_channel` | string | 是 | 支付渠道 |

响应 `data`：

- `membership_summary`

---

## 14. 关键接口示例链路

### 14.1 录歌进入编辑页

1. `POST /v1/projects`
2. `POST /v1/assets/upload` 上传人声
3. `POST /v1/assets/upload` 上传伴奏（可选）
4. `POST /v1/process-tasks`
5. `GET /v1/process-tasks/{task_id}` 轮询
6. `GET /v1/projects/{project_id}`
7. `GET /v1/projects/{project_id}/templates`

### 14.2 编辑页切模板和微调

1. `POST /v1/projects/{project_id}/switch-template`
2. `POST /v1/projects/{project_id}/render-preview`
3. `POST /v1/projects/{project_id}/save`

### 14.3 导出闭环

1. `POST /v1/exports`
2. `GET /v1/exports/{export_id}` 轮询
3. `GET /v1/exports/{export_id}/result`

---

## 15. 状态流转附录

### 15.1 `project_status`

| 状态 | 进入条件 | 成功去向 | 失败回退 | 重试入口 | 前端展示口径 |
|------|----------|----------|----------|----------|--------------|
| `draft` | 项目刚创建，还没有可用人声输入 | `input_ready` | 保持 `draft` | 继续录歌/导入 | 首页或输入页空态 |
| `input_ready` | 人声已上传，伴奏按需就绪，可发起处理 | `processing` | 保持 `input_ready` | 重新上传或发起处理 | 输入完成，等待处理 |
| `processing` | `initial_process` 或 `reprocess` 任务处于 `queued/running` | `editable` | 初次处理失败回 `input_ready`；已有可编辑快照时失败回 `editable`；无可用结果且不可恢复时记 `failed` | `POST /v1/process-tasks/{task_id}/retry` 或重新上传 | AI 处理中页 |
| `editable` | 已有至少一个可用 `snapshot` | `exporting` 或保持 `editable` | 保持 `editable` | 切模板、调参、保存、再次处理 | 编辑页主态 |
| `exporting` | 已创建导出任务且导出状态为 `created/rendering` | `exported` | 回退 `editable` | 重新创建导出任务 | 导出中浮层或导出进度页 |
| `exported` | 最近一次导出成功 | 保持 `exported` 或重新进入 `editable/exporting` | 保持 `exported` | 再次导出或重新编辑 | 导出成功浮层和作品详情入口 |
| `failed` | 当前无可用编辑结果，最近一次主处理链路失败且不可直接继续 | `input_ready` 或 `processing` | 保持 `failed` | 重新上传或重试处理 | 明确失败态，给出重试 CTA |

### 15.2 `task_status`

| 状态 | 进入条件 | 成功去向 | 失败回退 | 重试入口 | 前端展示口径 |
|------|----------|----------|----------|----------|--------------|
| `queued` | 任务已创建，等待调度 | `running` | `failed` / `cancelled` | 无 | 处理中，进度未开始 |
| `running` | AI 正在分析或渲染 | `succeeded` | `failed` / `cancelled` | 无 | 展示处理中步骤和进度 |
| `succeeded` | 已产出可编辑结果 | 结束 | 无 | 无 | 跳转编辑页 |
| `failed` | 处理超时、输入不支持或模型错误 | 结束 | 按 `project_status` 回退 | `POST /v1/process-tasks/{task_id}/retry` | 失败提示 + 重试 |
| `cancelled` | 任务被系统或用户取消 | 结束 | 回退到上一个可操作状态 | 重新发起任务 | 取消提示，不伪装成失败 |

### 15.3 `export_status`

| 状态 | 进入条件 | 成功去向 | 失败回退 | 重试入口 | 前端展示口径 |
|------|----------|----------|----------|----------|--------------|
| `created` | 导出任务刚创建，尚未开始渲染 | `rendering` | `failed` | 无 | 导出已开始 |
| `rendering` | AI 正在生成导出成品 | `succeeded` | `failed` | 无 | 导出中，禁止重复提交 |
| `succeeded` | 导出文件已可获取 | 结束 | 无 | 可再次创建导出任务 | 成功浮层 + 下载/分享 |
| `failed` | 渲染超时、资产丢失或导出服务异常 | 结束 | 项目状态回 `editable` | 重新发起 `POST /v1/exports` | 失败提示 + 返回编辑或重试 |

### 15.4 统一回退原则

1. 只要项目已存在可用 `snapshot`，预览失败和导出失败都不得把项目打回 `failed`。
2. 购买失败、恢复购买失败、高清导出被拦截，都不得污染 `project_status`。
3. `project_status` 的变化由服务端统一决定，前端只根据返回状态展示页面，不自行推断放行。

---

## 16. 待定项与冻结里程碑

以下内容仍待补齐：

| 项目 | 状态 | 冻结时间 | 说明 |
|------|------|----------|------|
| `purchase_channel` 最终枚举值 | 待定 | 2026-04-17 | 与渠道方案共同冻结 |
| `payment_payload` 的具体结构 | 待定 | 2026-04-17 | 依赖最终支付渠道 |
| `risk_tips` 的标准文案集合 | 待定 | 不阻塞 MVP 内测 | 由产品和法务统一补齐 |
| `nickname`、头像等非主链路用户资料字段 | 待定 | 不阻塞 MVP 内测 | 只影响非主链路资料展示 |

本轮已冻结：

1. 音频上传大小上限：`100 MB`
2. 导出文件格式默认值：`m4a`
3. 试听渲染超时口径：`30s`
4. 导出渲染超时口径：`300s`

---

## 17. 评审重点

本文件评审时，请重点确认以下问题：

1. 字段是否足够支撑主链路，不多也不少
2. 是否有两个接口承担了重复职责
3. 状态流转附录是否足够支撑前端展示、失败回退和重试入口
4. 导出和会员判断是否已足够清晰
5. 哪些待定项会阻塞首版开发
