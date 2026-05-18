# Claude Code Tools 系统架构分析报告

## 一、工具目录概览

源码位于 `source/src/tools/`，按功能分目录组织，每个目录通常包含：
- **`*Tool.ts` / `*Tool.tsx`** — 工具核心实现
- **`prompt.ts`** — 工具提示词描述
- **`UI.tsx`** — 渲染组件
- **`constants.ts`** — 常量定义

### 核心工具目录（约 40+ 个）

| 目录 | 作用 | 备注 |
|------|------|------|
| **BashTool** | Shell 命令执行 | 最复杂的工具，含权限、安全、路径校验等 |
| **FileReadTool** | 文件读取 | 支持图片、PDF、行号显示等 |
| **FileEditTool** | 文件编辑（patch） | 基于 diff 的精确编辑 |
| **FileWriteTool** | 文件写入 | 创建/覆写文件 |
| **GlobTool** | 文件名搜索 | |
| **GrepTool** | 文件内容搜索 | |
| **AgentTool** | 子代理管理 | 可嵌套、fork、后台运行子代理 |
| **SkillTool** | 技能（skill）执行 | |
| **WebSearchTool** | 网络搜索 | |
| **WebFetchTool** | 网页抓取 | |
| **ConfigTool** | 设置管理 | |
| **LSPTool** | 语言服务器协议 | |
| **MCPTool** | MCP 协议通用工具 | |
| **TaskCreate/Get/List/UpdateTool** | 任务管理 | v2 todo 系统 |
| **EnterPlanMode/ExitPlanModeTool** | 计划模式 | |
| **PowerShellTool** | PowerShell 执行 | Windows 专用 |
| **SendMessageTool** | 代理间通信 | |
| **ScheduleCronTool** | 定时任务 | |

---

## 二、工具基类/接口设计 (`Tool.ts`)

### `Tool` 类型（核心接口）

位于 `source/src/Tool.ts`，定义了工具的完整契约，主要方法：

```
Tool<Input, Output, Progress>
├── name: string                    // 工具名
├── aliases?: string[]              // 别名（向后兼容）
├── inputSchema: ZodSchema          // 输入校验（Zod v4）
├── outputSchema?: ZodSchema        // 输出校验
├── maxResultSizeChars: number      // 结果大小上限
│
├── call(args, context, canUseTool, parentMessage, onProgress)
│   → Promise<ToolResult>           // 核心调用逻辑
│
├── description(input, options)     // 动态描述生成
├── prompt(options)                 // 系统提示词
│
├── isEnabled(): boolean            // 启用状态
├── isConcurrencySafe(input): boolean // 是否支持并发
├── isReadOnly(input): boolean      // 是否只读
├── isDestructive?(input): boolean  // 是否破坏性操作
├── checkPermissions(input, context): Promise<PermissionResult> // 权限检查
│
├── validateInput?(input, context)  // 输入预校验
├── preparePermissionMatcher?(input) // 权限匹配器
│
├── userFacingName(input): string   // UI 显示名
├── isSearchOrReadCommand?(input)   // 搜索/读取判定
├── requiresUserInteraction?(): boolean
│
├── mapToolResultToToolResultBlockParam(content, toolUseID)  // 结果序列化
├── renderToolUseMessage(input, options)                     // UI 渲染
├── renderToolResultMessage(content, progress, options)      // 结果渲染
├── renderToolUseProgressMessage?(progress, options)         // 进度渲染
├── renderToolUseErrorMessage?(result, options)              // 错误渲染
├── renderToolUseRejectedMessage?(input, options)            // 拒绝渲染
├── renderGroupedToolUse?(toolUses, options)                 // 分组渲染
│
├── getToolUseSummary?(input)       // 紧凑摘要
├── getActivityDescription?(input)  // 活动描述
├── toAutoClassifierInput(input)    // 安全分类器输入
│
├── backfillObservableInput?(input) // 输入回填
├── interruptBehavior?(): 'cancel'|'block'  // 中断策略
│
├── isMcp?: boolean                 // MCP 工具标记
├── isLsp?: boolean                 // LSP 工具标记
├── shouldDefer?: boolean           // 是否可延迟加载
├── alwaysLoad?: boolean            // 是否始终加载
├── mcpInfo?: {serverName, toolName} // MCP 来源信息
└── strict?: boolean                // 严格模式
```

### `buildTool()` 工厂函数

关键的默认值机制：

```typescript
function buildTool<D extends ToolDef>(def: D): BuiltTool<D>
```

**默认值**（安全优先，fail-closed）：
- `isEnabled` → `true`
- `isConcurrencySafe` → `false`（默认不安全）
- `isReadOnly` → `false`（默认可写）
- `isDestructive` → `false`
- `checkPermissions` → `{ behavior: 'allow', updatedInput }`（委派给通用权限系统）
- `toAutoClassifierInput` → `''`（跳过分类器）
- `userFacingName` → `name`

### `Tools` 类型

```typescript
type Tools = readonly Tool[]
```

---

## 三、工具注册机制 (`tools.ts`)

位于 `source/src/tools.ts`，是工具注册中心。

### 注册流程

1. **`getAllBaseTools()`** — 返回所有内置工具的完整列表
   - 使用 dead code elimination（`feature()` / `process.env` 条件导入）
   - 按功能分条件注册（如 `isTodoV2Enabled()` 时加入 Task 工具）
   - 各类开关：`ENABLE_LSP_TOOL`、`isWorktreeModeEnabled()`、`isAgentSwarmsEnabled()` 等

2. **`getTools(permissionContext)`** — 过滤后的最终工具列表
   - `CLAUDE_CODE_SIMPLE` 模式：仅 Bash + Read + Edit
   - `isReplModeEnabled()`：隐藏 `REPL_ONLY_TOOLS` 中的原始工具
   - 调用每个 `tool.isEnabled()` 做细粒度开关
   - 调用 `filterToolsByDenyRules()` 过滤被拒绝的工具

3. **`assembleToolPool(permissionContext, mcpTools)`** — 合并内置 + MCP 工具
   - 内置工具优先级高于 MCP 工具（`uniqBy` 去重）
   - 各自按名称排序，保证 prompt cache 稳定性
   - MCP 工具也经过拒绝规则过滤

4. **`getMergedTools(permissionContext, mcpTools)`** — 简单合并（不排序去重）

### 条件注册（Feature Flags）

工具注册大量使用条件导入实现 dead code elimination：

```typescript
const SleepTool = feature('PROACTIVE') || feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null
```

支持的环境变量/功能标志包括：
- `USER_TYPE === 'ant'`（内部构建）
- `PROACTIVE`, `KAIROS`, `AGENT_TRIGGERS`, `COORDINATOR_MODE`
- `WORKFLOW_SCRIPTS`, `HISTORY_SNIP`, `UDS_INBOX`
- `ENABLE_LSP_TOOL`, `TERMINAL_PANEL`, `WEB_BROWSER_TOOL`

---

## 四、核心工具设计

### 1. BashTool (`BashTool/BashTool.tsx`)

最复杂的工具（1143+ 行），最重要的设计：

**安全多层防线**：
- `bashSecurity.ts`（2592 行）— 安全模式检测、命令注入防御
- `bashPermissions.ts`（2621 行）— 权限规则匹配引擎
- `modeValidation.ts` — 权限模式校验
- `readOnlyValidation.ts`（1990 行）— 只读命令白名单（git、gh、ripgrep 等）
- `pathValidation.ts` — 路径约束检查
- `sedValidation.ts` — sed 命令约束
- `commandSemantics.ts` — 命令语义分析（检测文件修改等）
- `destructiveCommandWarning.ts` — 破坏性命令警告

**关键设计亮点**：
- 自动后台化：长时间命令（>15s）自动转为后台任务
- 沙箱支持：通过 `shouldUseSandbox.ts` 判断是否需要沙箱
- 进度展示：2000ms 后显示进度提示
- 命令分类：搜索/读取命令自动折叠显示
- Git 操作跟踪：`shared/gitOperationTracking.ts`

### 2. FileEditTool (`FileEditTool/FileEditTool.ts`)

基于 diff 的精确编辑，核心特性：

- **精确匹配**：通过 `findActualString()` 找到目标代码块
- **diff 支持**：生成结构化 patch，支持回滚
- **Quote 风格保留**：`preserveQuoteStyle()`
- **安全检查**：校验危险文件（`.gitconfig`、`.bashrc` 等）

### 3. FileReadTool (`FileReadTool/FileReadTool.ts`)

多功能文件读取：

- **行号显示**：自动添加行号
- **图片处理**：压缩、缩放、OCR（`imageProcessor.ts`）
- **PDF 支持**：分页读取、大小限制
- **Token 预算**：根据剩余 token 动态调整读取量

### 4. FileWriteTool (`FileWriteTool/FileWriteTool.ts`)

文件创建/覆写：

- 自动创建父目录
- Git diff 记录
- LSP diagnostics 清理
- Skill 路径触发

### 5. AgentTool (`AgentTool/AgentTool.tsx`)

子代理管理（1397+ 行）：

- **子代理 Fork**：支持 `forkSubagent.ts`
- **代理内存管理**：`agentMemory.ts`、`agentMemorySnapshot.ts`
- **内置代理类型**：`built-in/` 目录下定义（通用、探索、规划、验证等）
- **后台任务**：`LocalAgentTask` + `RemoteAgentTask`
- **Worktree 支持**：隔离工作目录

---

## 五、权限系统与审批机制

### 系统架构

```
types/permissions.ts                    ← 纯类型定义（避免循环依赖）
utils/permissions/
├── PermissionResult.ts                 ← 权限结果类型（'allow'|'deny'|'ask'）
├── PermissionMode.ts                   ← 权限模式
├── PermissionRule.ts                   ← 规则类型
├── permissions.ts                      ← 核心权限检查引擎（1486 行）
├── permissionsLoader.ts               ← 规则加载
├── permissionRuleParser.ts            ← 规则解析
├── permissionSetup.ts                 ← 设置向导
├── permissionExplainer.ts             ← 权限解释器
├── filesystem.ts                      ← 文件系统权限（1777 行）
├── shellRuleMatching.ts               ← Shell 规则匹配
├── bashClassifier.ts                  ← Bash 命令分类器
├── yoloClassifier.ts                  ← 安全分类器（auto 模式）
├── classifierShared.ts                ← 分类器共享逻辑
├── denialTracking.ts                  ← 拒绝追踪（防止死循环）
├── autoModeState.ts                   ← Auto 模式状态
├── bypassPermissionsKillswitch.ts     ← 绕过权限的熔断开关
└── shadowedRuleDetection.ts           ← 规则冲突检测
```

### 权限模式

```typescript
type ExternalPermissionMode = 
  | 'acceptEdits'      // 接受编辑
  | 'bypassPermissions' // 绕过权限
  | 'default'          // 默认（每次询问）
  | 'dontAsk'          // 不询问
  | 'plan'             // 计划模式

type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
```

### 权限检查流程

1. **Tool 级别** — 每个工具实现 `checkPermissions()` 返回 `PermissionResult`
2. **通用权限系统** — `permissions.ts` 中的核心引擎处理规则匹配
3. **规则系统**：
   - 来源：用户设置、项目设置、CLI 参数、session、策略
   - 行为：`allow` / `deny` / `ask`
   - 粒度：工具名 + 可选内容模式（如 `Bash(git *)`）
4. **自动分类器**（auto 模式）— 使用 AI 分类器自动判定
5. **文件系统权限** — `filesystem.ts` 处理路径权限
6. **拒绝追踪** — 防止工具反复被拒绝后死循环

### 权限上下文

```typescript
type ToolPermissionContext = {
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  shouldAvoidPermissionPrompts?: boolean  // 后台代理自动拒绝
  awaitAutomatedChecksBeforeDialog?: boolean
  prePlanMode?: PermissionMode
}
```

### 工具限制集合

在 `constants/tools.ts` 中定义：

- **`ALL_AGENT_DISALLOWED_TOOLS`** — 子代理禁止使用的工具（TaskOutput、ExitPlanMode 等）
- **`CUSTOM_AGENT_DISALLOWED_TOOLS`** — 自定义代理额外禁止的工具
- **`ASYNC_AGENT_ALLOWED_TOOLS`** — 异步代理允许的工具（只读操作 + 部分写操作）
- **`COORDINATOR_MODE_ALLOWED_TOOLS`** — 协调者模式工具白名单

---

## 六、总体架构总结

### 架构亮点

1. **类型安全优先**
   - TypeScript 泛型深度应用，`buildTool()` 保留 literal 类型
   - Zod v4 schema 校验所有输入输出
   - `DeepImmutable` 保护权限上下文

2. **插件式工具注册**
   - 每种工具独立目录，通过 `tools.ts` 统一注册
   - 条件导入 + dead code elimination 实现零成本抽象
   - Feature flags 控制工具可见性

3. **多层安全体系**
   - 工具级别：每个工具自行实现 `checkPermissions()`
   - 规则引擎：`permissions.ts` 统一处理权限规则
   - 文件系统：路径白名单、危险文件保护
   - Bash 安全：AST 解析、命令分类、只读验证、沙箱

4. **细粒度的权限模型**
   - 4 种行为（allow/deny/ask/auto）
   - 7+ 种规则来源
   - 工具 + 内容双维度匹配
   - 拒绝追踪 + 自动 fallback

5. **丰富的 UI 渲染体系**
   - 工具调用/进度/结果/错误/拒绝 各有独立渲染器
   - 分组渲染支持并行工具调用
   - 搜索/读取操作自动折叠
   - Transcript 搜索文本提取

6. **MCP 深度集成**
   - `MCPTool` 通用适配器
   - `assembleToolPool()` 合并内置 + MCP 工具
   - MCP 工具也经过权限系统过滤

### 架构图（逻辑层次）

```
┌─────────────────────────────────────────────────┐
│                   LLM / Agent                    │
├─────────────────────────────────────────────────┤
│                 Tool Dispatcher                   │
│  assembleToolPool() → getTools() → getAllBase()  │
├─────────────────────────────────────────────────┤
│  ┌───────┐ ┌──────┐ ┌──────┐ ┌────────┐ ┌────┐  │
│  │ Bash  │ │ Read │ │ Edit │ │ Write  │ │ ...│  │
│  │ Tool  │ │ Tool │ │ Tool │ │ Tool   │ │    │  │
│  └───┬───┘ └──┬───┘ └──┬───┘ └───┬────┘ └────┘  │
│      │        │         │         │               │
├──────┴────────┴─────────┴─────────┴───────────────┤
│              Permission System                     │
│  checkPermissions → permissions.ts → rules        │
│  Bash: security → permissions → readOnlyValidation│
│  File: filesystem.ts → path guards                │
├───────────────────────────────────────────────────┤
│              MCP / External Tools                  │
│  MCPTool → ListMcpResources → ReadMcpResource     │
└───────────────────────────────────────────────────┘
```
