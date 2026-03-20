# SingPolish

唱修（SingPolish）是一款面向普通用户的 AI 唱歌修音产品，让用户录一遍歌就能自动完成修音、人声增强和风格化成片。

SingPolish is an AI vocal polishing product for everyday users, turning a single vocal recording into a polished track with pitch correction, vocal enhancement, and style-based rendering.

---

## 项目简介

SingPolish 聚焦“唱后修音”场景，目标不是做复杂的专业 DAW，也不是做高风险的名人翻唱工具，而是让普通用户用更低门槛完成一首歌的后期处理。

核心能力包括：

- 自动音高校正
- 自动节奏微调
- 自动降噪
- 自动人声增强
- 风格化成片
- 一键导出可发布版本

---

## 产品定位

**一句话定位：**  
让不会后期的人，唱一遍就拿到一个明显更好听、可直接发布的版本。

**目标用户：**

- 翻唱 / K 歌作品发布用户
- 轻度内容创作者
- 半专业音乐爱好者

**第一阶段不做：**

- 明星 / 公众人物声线模仿
- 开放式 AI cover 社区
- 复杂多轨编辑器
- 完整 AI 作曲编曲
- 用户公开上传声线市场

---

## 仓库说明

当前主仓库：

- `singpolish`：项目主仓库 / 产品主入口

随着项目推进，代码会按职责逐步拆分为以下仓库：

- `singpolish-app`：移动端应用（iOS / Android）
- `singpolish-api`：后端 API 服务
- `singpolish-admin`：管理后台
- `singpolish-web`：官网 / Landing Page
- `singpolish-ai`：AI 音频处理与模型服务

---

## 推荐拆端结构

### 1. singpolish-app
客户端应用，负责：

- 用户登录
- 录歌
- 导入人声 / 伴奏
- 修音编辑
- 导出与分享
- 订阅购买

### 2. singpolish-api
业务后端，负责：

- 用户体系
- 项目管理
- 文件上传与存储
- 任务调度
- 导出记录
- 订阅与计费
- 埋点与统计

### 3. singpolish-ai
AI 音频处理服务，负责：

- 音高检测
- 自动修音
- 节奏微调
- 降噪
- 人声增强
- 风格模板渲染
- 后续扩展的和声/声线能力

### 4. singpolish-admin
管理后台，负责：

- 用户管理
- 内容与模板管理
- 订阅订单管理
- 任务状态排查
- 模型配置开关
- 运营数据查看

### 5. singpolish-web
官网与展示站点，负责：

- 产品介绍
- 下载入口
- 功能说明
- 定价页
- 帮助中心
- 品牌展示

---

## 项目目标

SingPolish 的第一阶段目标是验证这件事：

> 用户是否愿意为“唱一遍就能自动出片”的 AI 修音体验持续使用和付费。

当前 MVP 重点关注：

- 录歌 / 导入人声
- 自动修音
- 自动人声增强
- 风格模板切换
- 原声 / 修后 A/B 对比
- 导出成品

---

## MVP 功能范围

### P0
- 用户登录 / 游客体验
- 录歌
- 导入人声
- 导入伴奏
- 自动识别音高 / 节奏
- 自动音高校正
- 自动节奏微调
- 自动降噪
- 自动人声增强
- 风格模板切换
- 原声 / 修后 A/B 对比
- 导出音频
- 我的作品管理

### P1
- 逐句重录
- 智能和声
- 情绪模板
- 视频导出
- 参考作品风格靠拢

### P2
- 用户自有声线训练
- 授权声线库
- 更高级的 AI vocal production 能力

---

## 技术方向

建议采用以下整体结构：

### 客户端
- Flutter / React Native / 原生 iOS & Android（二选一）
- 音频录制与播放
- 波形可视化
- 本地缓存与项目草稿

### 服务端
- Node.js / NestJS 或 Go
- REST API / GraphQL
- 对象存储（音频文件）
- 任务队列
- 订阅支付集成

### AI 服务
- Python
- PyTorch / ONNX
- 音高检测与对齐
- 人声增强与风格处理
- 音频渲染流水线

---

## 目录规划（主仓库阶段）

在项目尚未完全拆仓前，推荐先按 monorepo 思路组织：

```bash
singpolish/
├── README.md
├── docs/
│   ├── prd/
│   ├── design/
│   └── tech/
├── apps/
│   ├── mobile/
│   ├── admin/
│   └── web/
├── services/
│   ├── api/
│   └── ai/
├── packages/
│   ├── shared/
│   └── ui/
└── scripts/
