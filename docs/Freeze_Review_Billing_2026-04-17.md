# SingPolish 支付关键项冻结评审 2026-04-17

## 1. 评审目标

在 `PJT-04` 进入完整导出与支付联调前，冻结以下支付关键项：

1. `purchase_channel` 的最终枚举
2. `payment_payload` 的最终结构
3. 购买成功后的回跳规则
4. 游客购买与恢复购买的前置限制

关联文档：

- `docs/PRD_API_Freeze.md`
- `docs/PRD_Billing_Membership.md`
- `docs/PRD_Test_Integration.md`

---

## 2. 当前默认口径

| 项目 | 当前口径 | 已写入位置 |
|------|----------|------------|
| 游客购买 | 先升级正式账号，再购买 | `docs/PRD_Billing_Membership.md` |
| 恢复购买 | 仅正式账号可用 | `docs/PRD_Billing_Membership.md` |
| 购买回跳 | 返回原页面，保留原状态与导出选择 | `docs/PRD_Billing_Membership.md` |
| `purchase_channel` | 待冻结 | `docs/PRD_API_Freeze.md` |
| `payment_payload` | 待冻结 | `docs/PRD_API_Freeze.md` |

---

## 3. 评审问题

### 3.1 渠道枚举

- 首发只上 `apple_iap`，还是同时支持更多渠道？
- 不同平台是否共用一套 `purchase_channel` 枚举？
- 是否需要保留测试渠道或沙盒渠道枚举？

### 3.2 支付载荷

- `payment_payload` 是否按渠道透传原始字段，还是统一成标准化结构？
- 客户端最小必需字段是什么？
- API 是否需要额外返回 `order_token`、`expire_at`、`redirect_url` 一类字段？

### 3.3 回跳与状态恢复

- 购买成功后是否一律返回原页面原状态？
- 高清导出拦截后，成功购买是否直接恢复到导出页并保留 `quality_level=hd`？
- 购买失败、取消、恢复失败时，是否需要额外记录埋点和日志？

---

## 4. 冻结退出条件

本次评审结束时，必须输出：

1. 最终 `purchase_channel` 枚举
2. 最终 `payment_payload` 字段结构
3. 回跳流程图
4. App、API、QA 的联调清单
5. 是否新增支付相关埋点

---

## 5. 决议记录

| 项目 | 最终决定 | 负责人 | 完成日期 | 备注 |
|------|----------|--------|----------|------|
| `purchase_channel` | 待定 | | | |
| `payment_payload` | 待定 | | | |
| 回跳规则 | 待定 | | | |
| 游客购买限制 | 待定 | | | |

---

## 6. 会后动作

- App：按最终渠道实现支付拉起和回跳恢复
- API：更新订单创建、订单查询和恢复购买接口文档
- QA：补齐付费与恢复购买回归用例
- 数据：确认 `paywall_shown`、`order_created`、`order_paid`、`order_failed`

