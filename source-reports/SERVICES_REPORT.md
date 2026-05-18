# Claude Code Services 层架构报告

## 一、总览

Claude Code 的 `services/` 层位于 `source/src/services/`，包含约 20 个子目录 + 若干顶层单文件，总计约 130 个 TypeScript 文件。它是 CLI 工具的核心"服务层"，位于底层 `utils/` 工具库和上层 UI/State 之间。

### 目录结构

```
services/
├── analytics/         # 遥测与分析（Datadog + 1P 事件日志 + GrowthBook）
├── api/               # Anthropic API 客户端（HTTP 通信、重试、错误处理）
├── mcp/               # MCP 协议集成（客户端、认证、配置、Channel）
├── plugins/           # 插件系统（安装、启用、CLI 命令）
├── policyLimits/      # 组织策略限制（远程获取、缓存、背景轮询）
├── remoteManagedSettings/ # 企业远程设置管理
├── settingsSync/      # 设置跨环境同步
├── teamMemorySync/    # 团队记忆同步
├── oauth/             # OAuth 认证流
├── tools/             # 工具执行框架
│   ├── toolExecution.ts
│   ├── toolOrchestration.ts
│   ├── StreamingToolExecutor.ts
│   └── toolHooks.ts
├── tips/              # 提示系统
├── lsp/               # 语言服务器协议集成
├── AgentSummary/      # Agent 摘要
├── SessionMemory/     # 会话记忆
├── compact/           # 对话压缩
├── autoDream/         # 自动规划
├── MagicDocs/         # 文档生成
├── PromptSuggestion/  # 提示建议
├── extractMemories/   # 记忆提取
├── toolUseSummary/    # 工具使用摘要
├── voice.ts           # 语音服务
├── vcr.ts             # VCR（录制回放）
├── notifier.ts        # 通知服务
└── ...                # 其他顶层文件
```

---

## 二、API 服务 (api/)

**文件列表：** `client.ts`, `bootstrap.ts`, `errors.ts`, `usage.ts`, `withRetry.ts`, `logging.ts`, `claude.ts`, `filesApi.ts`, `adminRequests.ts`, `grove.ts`, `sessionIngress.ts`, `dumpPrompts.ts`, `referral.ts`, `ultrareviewQuota.ts`, `metricsOptOut.ts`, `overageCreditGrant.ts`, `firstTokenDate.ts`, `promptCacheBreakDetection.ts`, `emptyUsage.ts`, `errorUtils.ts`

### 设计模式

**1. HTTP 客户端封装 (`client.ts`)**
- 包装 `axios`，提供统一的 API 请求接口
- 处理认证（API Key / OAuth Token）
- 集成错误分类、重试、日志

**2. 重试策略 (`withRetry.ts` ~22,762 字符)**
- 指数退避算法
- `getRetryDelay(attempt: number)` 计算延迟
- 超时包装 `wrapFetchWithTimeout()` — 区分 GET（SSE 长连接，跳过超时）和 POST/HEAD（防止连接泄漏）

**3. 错误体系 (`errors.ts` ~22,041 字符)**
- `TelemetrySafeError` — 可安全上报遥测的错误基类
- 按 HTTP 状态码和错误类型分类
- 支持 `classifyAxiosError()` 将网络错误、认证错误、超时等归类

**4. 模块化设计**
- 每个功能独立文件：用量跟踪 (`usage.ts`)、日志 (`logging.ts`)、引导 (`bootstrap.ts`)、文件API (`filesApi.ts`)、管理请求 (`adminRequests.ts`)
- 使用 Zod 进行运行时 Schema 验证

---

## 三、MCP 集成 (mcp/)

**文件列表：** `client.ts` (3,348行), `config.ts` (1,578行), `types.ts`, `auth.ts` (2,465行), `xaa.ts`, `xaaIdpLogin.ts`, `oauthPort.ts`, `utils.ts`, `normalization.ts`, `useManageMCPConnections.ts` (1,141行), `channelNotification.ts`, `channelAllowlist.ts`, `channelPermissions.ts`, `officialRegistry.ts`, `vscodeSdkMcp.ts`

### 架构特点

**1. 多层传输协议支持 (`types.ts`)**
- `McpStdioServerConfig` — 子进程 stdio 通信
- `McpSSEServerConfig` — SSE (HTTP 流)
- `McpSSEIDEServerConfig` — SSE 通过 IDE
- `McpWebSocketIDEServerConfig` — WebSocket 通过 IDE
- `McpHTTPServerConfig` — HTTP Streamable
- `McpWebSocketServerConfig` — 直接 WebSocket
- `McpSdkServerConfig` — SDK 级集成
- 联合类型 `MCPServerConnection` 表示连接状态：Connected / Failed / NeedsAuth / Pending / Disabled

**2. OAuth 认证体系 (`auth.ts` ~88K)**
- 完整的 OAuth 2.0 认证流程实现
- Authorization Code + PKCE
- Token 刷新、令牌持久化（安全存储）
- 本地 HTTP 回调服务器接收 OAuth 回调
- 端口发现 (`oauthPort.ts`) — 随机端口选择，Windows 和 Unix 不同范围
- 敏感参数脱敏日志

**3. XAA (Cross-App Access) (`xaa.ts`)**
- 企业无浏览器认证方案（SEP-990 规范）
- 链式令牌交换：IdP id_token → ID-JAG → access_token
- 基于 RFC 8693 Token Exchange + RFC 7523 JWT Bearer Grant
- 四层架构：2 个 Layer-2 原子操作 + 1 个 Layer-3 编排器
- 超时处理：用户取消信号和超时的 AbortSignal.any 组合

**4. IdP 集成 (`xaaIdpLogin.ts`)**
- OIDC Discovery 发现 IdP 元数据
- 客户端密钥管理
- 令牌缓存与刷新

**5. 配置管理 (`config.ts` ~51K)**
- 读写 `.mcp.json` 文件（原子写入：temp → datasync → rename）
- 保留文件权限（`chmod` 恢复）
- 签名去重：`getMcpServerSignature()` 基于 command+args 或 URL 计算签名
- 插件 MCP 服务器去重：手动配置 > 插件配置 > claude.ai 连接器
- CCR 代理 URL 展开 (`unwrapCcrProxyUrl`)
- 支持多种 MCP 配置来源：手动、插件、Claude.ai 连接器、企业配置

**6. 客户端实现 (`client.ts` ~119K)**
- 使用 `@modelcontextprotocol/sdk` 官方 SDK
- 自定义传输实现：SSEClientTransport、StdioClientTransport、StreamableHTTPClientTransport
- 工具/指令/资源发现：`fetchToolsForClient()`、`fetchCommandsForClient()`、`fetchResourcesForClient()`
- 重连逻辑：`reconnectMcpServerImpl()`
- Skills (MCP_SKILLS feature flag)

**7. Channel 系统**
- 允许 MCP 服务器向对话推送消息 (`channelNotification.ts`)
- 插件白名单 (`channelAllowlist.ts`) — GrowthBook 远程配置
- 权限中继 (`channelPermissions.ts`) — 结构化权限回复

**8. 官方注册表 (`officialRegistry.ts`)**
- 从 `api.anthropic.com/mcp-registry/v0/servers` 拉取官方 MCP 服务器列表
- URL 归一化匹配，用于日志/审计

---

## 四、Analytics 遥测系统 (analytics/)

**文件列表：** `index.ts`, `config.ts`, `sink.ts`, `datadog.ts` (307行), `growthbook.ts` (1,155行), `metadata.ts` (973行), `firstPartyEventLogger.ts`, `firstPartyEventLoggingExporter.ts`, `sinkKillswitch.ts`

### 架构设计

**1. 延迟绑定队列模式**
```
event → queue → (app initializes) → bind sink → drain queue
```
- `logEvent()` 在应用启动初期即可安全调用
- sink 绑定后才真正发送，启动前事件暂存队列

**2. 双路发送 (Dual Sink)**
- **Datadog** (`datadog.ts`)：通过 Statsig feature gate `tengu_log_datadog_events` 控制
  - 允许事件白名单（约 50 个事件类型）
  - 批量发送（最大 100 条/批，15s 间隔）
  - 5s 网络超时
  - `_PROTO_*` 字段被剥离（PII 保护）
- **1P 事件日志** (`firstPartyEventLogger.ts`)：基于 OpenTelemetry
  - 使用 `@opentelemetry/sdk-logs` 的 LoggerProvider
  - BatchLogRecordProcessor 异步批量发送
  - 支持事件采样 (`tengu_event_sampling_config`)
  - 保留 `_PROTO_*` 字段到特权 BigQuery 列

**3. GrowthBook 功能标记 (`growthbook.ts` ~40K)**
- 远程配置 + A/B 实验平台
- 用户属性：UUID、sessionId、deviceID、platform、organizationUUID、subscriptionType 等
- API 密钥从 `constants/keys.ts` 获取
- 缓存机制：`getFeatureValue_CACHED_MAY_BE_STALE()` 允许返回过期值
- 5 分钟后台自动刷新
- 实验曝光数据存储与延迟上报

**4. 元数据丰富 (`metadata.ts` ~32K)**
- 单真相源：`getEventMetadata()` 收集所有上下文信息
- 字段包括：platform、model、provider、git info、WSL 版本、agent 信息等
- 安全标记类型 (`I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`) — TypeScript `never` 类型，仅用作类型转换标签

**5. 隐私控制 (`config.ts`)**
- `isAnalyticsDisabled()` — 测试环境、3P 提供商（Bedrock/Vertex/Foundry）、隐私级别决定
- `isFeedbackSurveyDisabled()` — 反馈调查禁用条件

**6. Killswitch (`sinkKillswitch.ts`)**
- 远程关闭 sink，不发送任何事件

---

## 五、Plugin 插件系统 (plugins/)

**文件列表：** `pluginOperations.ts` (1,088行), `pluginCliCommands.ts` (344行), `PluginInstallationManager.ts` (184行)

### 架构设计

**1. 三层架构**
```
pluginCliCommands.ts (CLI 层) → pluginOperations.ts (核心操作) → utils/plugins/ (底层实现)
```
- **CLI 层** (`pluginCliCommands.ts`)：处理 console 输出、`process.exit()`、遥测事件，是 CLI 命令的薄包装
- **核心操作** (`pluginOperations.ts`)：纯函数，不操作 console/exit，返回 Result 对象
- **底层工具** (`utils/plugins/`)：磁盘 I/O、缓存、市场解析

**2. 安装范围 (Scope)**
- `'user'` — 全局用户级别
- `'project'` — 项目共享级别 (`.claude/settings.json`)
- `'local'` — 本地覆盖级别
- `'managed'` — 企业托管（仅从 managed-settings.json 安装）
- 优先级：local > project > user

**3. 操作流程**
- 安装：搜索市场 → 写入设置（声明意图）→ 缓存插件 + 版本记录
- 卸载：查找插件 → 检查反向依赖 → 更新设置 → 清理缓存
- 启用/禁用：切换 settings.json 中的 `enabledPlugins` 布尔值
- 更新：检查市场新版本 → 下载 → 原子替换

**4. 后台安装 (`PluginInstallationManager.ts`)**
- 启动时自动执行市场 reconciliation
- 差异检测：`diffMarketplaces()` 对比已声明 vs 已实现
- AppState 进度更新（pending → installing → installed/failed）
- 安装后自动刷新插件缓存 + 重建 MCP 连接

**5. 策略限制**
- `isPluginBlockedByPolicy()` 检查组织政策
- `installResolvedPlugin()` 返回详细的失败原因枚举

---

## 六、Policy Limits 策略限制系统 (policyLimits/)

**文件列表：** `index.ts` (663行), `types.ts`

### 设计模式

**与 Remote Managed Settings 对称设计：**

| 特性 | Policy Limits | Remote Managed Settings |
|------|--------------|------------------------|
| 端点 | `/api/claude_code/policy_limits` | `/api/claude_code/settings` |
| 缓存文件 | `policy-limits.json` | 设置文件 |
| 轮询间隔 | 1 小时 | 1 小时 |
| 超时 | 10s | 10s |
| 最大重试 | 5 | 5 |
| 失败行为 | fail open | fail open |
| ETag | sha256 checksum (If-None-Match) | sha256 checksum (If-None-Match) |
| 加载 Promise | 30s 超时 | 30s 超时 |

### 关键实现

- `initializePolicyLimitsLoadingPromise()` — 提前创建 Promise，允许其他系统 await
- 资格检查：仅 firstParty 提供商、仅 Team/Enterprise OAuth 用户
- 认证：API Key OAuth 双支持，分离 `getSettings()` 避免循环依赖
- 会话级缓存 `sessionCache`：模块级单例

---

## 七、Remote Managed Settings 远程管理 (remoteManagedSettings/)

**文件列表：** `index.ts` (638行), `types.ts`, `syncCache.ts`, `syncCacheState.ts`, `securityCheck.tsx`

### 设计模式

**1. 三层缓存架构**
```
远程 API → 文件缓存 (~/.claude/) → 会话缓存 (内存) → 应用
```
- 启动时从文件缓存加载立即生效（避免 API 延迟）
- 后台异步拉取最新设置
- 文件写入原子化：`open → writeFile → datasync → close`

**2. 安全变更检测 (`securityCheck.tsx`)**
- 检测危险设置变更
- 用户确认对话框（React 组件）
- 防止恶意远程设置自动生效

**3. 变更通知**
- `settingsChangeDetector.notifyChange('policySettings')` — 触发环境变量、遥测、权限的热重载
- 轮询检测到变化后触发

**4. 认证隔离**
- `getRemoteSettingsAuthHeaders()` 避免与 `getSettings()` 的循环依赖
- 支持 API Key 和 OAuth 双认证

---

## 八、Settings Sync 设置同步 (settingsSync/)

**文件列表：** `index.ts` (581行), `types.ts`

### 核心功能
- 交互式 CLI：增量上传本地设置（仅变更的条目）
- CCR (Cloud Code Run)：下载远程设置到本地
- 后台异步执行，不阻塞主流程
- 通过 GrowthBook gate `tengu_enable_settings_sync_push` 控制
- 文件大小限制 500KB
- 仅 OAuth 用户可用

---

## 九、整体架构风格总结

### 1. 面向接口的模块化设计
- 每个子系统独立目录，高度内聚
- 通过 `types.ts` 导出类型定义，通过 `index.ts` 导出公共 API
- 模块间通过 Promise 协调启动时序（`initializeXxxLoadingPromise` 模式）

### 2. 故障开放 (Fail Open)
- **核心原则**：远程服务不可用时，继续使用本地缓存或默认值运行
- Policy Limits：API 失败 → 无限制继续
- Remote Settings：API 失败 → 使用陈旧缓存或空设置
- MCP 连接：失败 → 标记状态，不阻塞整体功能

### 3. 分层重试与指数退避
- 统一使用 `getRetryDelay(attempt)` 计算延迟
- `DEFAULT_MAX_RETRIES = 5` 是常见配置
- `skipRetry` 标记（认证错误等不重试）

### 4. 特性标记驱动 (Feature Gates)
- GrowthBook 作为远程配置中心
- `getFeatureValue_CACHED_MAY_BE_STALE()` 允许使用过时值避免阻塞
- 常见命名风格：`tengu_*`（如 `tengu_harbor`、`tengu_log_datadog_events`）
- Bun 编译时 `feature()` 宏用于条件编译

### 5. Reactive 状态集成
- React Hooks 形式：`useManageMCPConnections.tsx`、`usePolicyLimits`（若有）
- 通过 `AppState` 和 `setAppState` 连接状态管理
- `settingsChangeDetector.notifyChange()` 发布/订阅模式

### 6. PII 安全设计
- `_PROTO_*` 字段命名约定
- `stripProtoFields()` 在通用后端剥离敏感字段
- 类型标记 `I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 和 `I_VERIFIED_THIS_IS_PII_TAGGED`
- 敏感 OAuth 参数日志脱敏

### 7. 异步启动协调
```typescript
// 典型模式
initializeXxxLoadingPromise()  // 在 init.ts 早期调用
loadXxxSettings()              // 启动时调用
waitForXxxToLoad()             // 其他系统等待
```
- 每个子系统有独立的加载 Promise
- 30 秒超时防止死锁
- 测试用 reset 函数（`_resetXxxForTesting`）

### 8. 原子文件操作
- MCP 配置、远程设置、缓存文件的写入都采用 `temp → write → datasync → rename` 模式
- 保留文件权限
- 优雅清理临时文件

---

## 十、关键设计决策 (Key Decisions)

| 决策 | 理由 |
|------|------|
| `wrapFetchWithTimeout` 对 GET 跳过超时 | SSE 长连接需要持久保持 |
| MCP 去重签名基于 command/URL | 内容去重而非名称去重，防止同一个服务器被多次启动 |
| Analytics 使用延迟绑定队列 | 启动早期即可安全调用，不必等所有初始化完成 |
| Remote Settings 缓存优先 | 启动时从文件立即加载，避免 API 延迟影响用户体验 |
| Plugin 三层架构 | 分离 CLI 副作用、核心逻辑、底层 I/O，便于测试和 UI 复用 |
| Policy Limits / Remote Settings 对称设计 | 复用相同的 fail-open、ETag 缓存、轮询模式 |
| 分析元数据使用 `_PROTO_*` 命名 | 区分 PII 字段，在通用后端自动剥离，仅保留到特权列 |
