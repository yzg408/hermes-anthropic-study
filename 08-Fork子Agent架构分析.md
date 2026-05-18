# Fork 子 Agent 架构分析

## 概述

Claude Code 有两种 "Fork"：**runtim level fork**（在同一个进程内创建子 agent 实例）和 **session level fork**（复制整个对话到新 session 文件）。核心价值是**节省 ~50% token 成本**（通过 prompt cache 共享）。

---

## 一、Fork 的种类与触发路径

### 1.1 Agent Tool 隐式 Fork (`AgentTool.tsx`)

当 `subagent_type` 参数**省略**且 `FORK_SUBAGENT` 功能开关开启时：

```
Agent(prompt="帮我重构这个函数")
  ↓ subagent_type === undefined
  ↓ isForkSubagentEnabled() === true
  ↓ selectedAgent = FORK_AGENT (合成 agent 定义)
```

关键代码（`AgentTool.tsx` 第 322-335 行）：

```typescript
const effectiveType = subagent_type ?? 
  (isForkSubagentEnabled() ? undefined : GENERAL_PURPOSE_AGENT.agentType);
const isForkPath = effectiveType === undefined;
```

**优势**：Model 不需要知道 agent 类型，直接"分发任务"，省去 agent 选择开销。

**递归保护**（第 332 行）：

```typescript
if (toolUseContext.options.querySource === `agent:builtin:${FORK_AGENT.agentType}` 
    || isInForkChild(toolUseContext.messages)) {
  throw new Error('Fork is not available inside a forked worker.');
}
```

双重防护：`querySource`（不受 compact 影响）+ 对话中搜索 `FORK_BOILERPLATE_TAG`。

### 1.2 `/fork` Slash 命令 (`branch.ts`)

完全不同的路径——复制整个对话 transcript 到新 session 文件：

- 读取当前 session 的 JSONL transcript
- 将所有 main conversation 消息复制为新 sessionId，添加 `forkedFrom` 追踪
- 自动生成分支名（带 `(Branch)` / `(Branch 2)` 后缀防碰撞）
- 通过 `context.resume()` 跳转到新 session

**用途**：用户手动创建对话分支，类似 Git branch。

### 1.3 `/btw` Side Question (`sideQuestion.ts`)

轻量级 fork——使用 `runForkedAgent` 在后台回答用户"插问"：

- 复用父对话的 prompt cache（`cacheSafeParams`）
- 无 tools（全部 deny）
- 1 turn 限制
- 不写入 cache（`skipCacheWrite: true`）
- 不打断主 agent 的工作流

### 1.4 其他 fork 消费者

- `sessionMemory.ts`：后台记忆摘要（batch + incremental）
- `agentSummary.ts`：agent 任务摘要
- `processSlashCommand.tsx`：slash 命令执行
- Supervisor agent、coordinator 模式

---

## 二、核心设计：`forkSubagent.ts`

### 2.1 合成 Agent 定义 `FORK_AGENT`

```typescript
export const FORK_AGENT = {
  agentType: 'fork',
  tools: ['*'],           // 继承父级全部 tools
  maxTurns: 200,
  model: 'inherit',       // 保持和父级相同 model
  permissionMode: 'bubble', // 权限提示冒泡到父 terminal
  getSystemPrompt: () => '', // 未使用！由 override 提供
}
```

关键设计决策：
- **`tools: ['*']`** + `useExactTools` → 子 agent 获得**与父级完全相同的 tool 列表**（包括序列化结果），这是 cache 共享的前提
- **`permissionMode: 'bubble'`** → 权限提示回到父 terminal，不会静默拒绝
- **`model: 'inherit'`** → 保持上下文长度一致
- **`getSystemPrompt` 返回空字符串** → 真实 system prompt 由 `override.systemPrompt` 传入父级的已渲染字节

### 2.2 Fork 消息构建 `buildForkedMessages()`

**这是整个 fork 设计的核心——最大化 prompt cache 命中率。**

```
构建后的消息结构：

[...原有历史记录..., assistant(全部tool_use块), user(占位tool_results..., 子任务指令)]
                                               ↑                                 ↑
                                         所有 fork 子共用             每个子不同
                                         完全相同的占位符              （唯一差异化部分）
```

**占位符统一**（第 93 行）：

```typescript
const FORK_PLACEHOLDER_RESULT = 'Fork started — processing in background'
```

所有 fork 子 agent 使用**完全一样的占位符文本**，因此 API 请求前缀（cache key）完全相同。

**差异化指令**（第 171-197 行）：

每个子 agent 的指令包含严苛的约束模板：
1. "你是 fork worker，不是主 agent" 
2. 不对话、不提问、不编辑评论
3. 直接使用 tools：Bash、Read、Write
4. 修改文件要先 commit
5. 输出格式固定：`Scope:` → `Result:` → `Key files:` → `Files changed:` → `Issues:`

### 2.3 `isInForkChild()` 递归检测

通过扫描消息内容中是否包含 `<${FORK_BOILERPLATE_TAG}>` 标签来确定是否在 fork 子 agent 上下文中。这使得 fork 子 agent 无法再次 fork。

---

## 三、核心设计：`forkedAgent.ts`

### 3.1 `CacheSafeParams` 类型（第 57-68 行）

```typescript
export type CacheSafeParams = {
  systemPrompt: SystemPrompt      // 必须与父级匹配
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext  // 包含 tools、model 等
  forkContextMessages: Message[]  // 父级对话消息（cache prefix）
}
```

各字段对应 Anthropic API cache key 的组成部分：system prompt、tools、model、messages prefix、thinking config。

### 3.2 `createSubagentContext()`（第 345-462 行）

**创建与父级隔离的子 agent 运行时上下文**，这是 fork 最核心的基础设施：

**默认隔离策略：全部可变状态隔离 + 不可变状态共享**

| 字段 | 策略 | 原因 |
|------|------|------|
| `readFileState` | 克隆（`cloneFileStateCache`） | 防止子 agent 污染父级缓存 |
| `abortController` | 新建子 controller 链接到父（`createChildAbortController`） | 父级 abort 传播到子，但子自主 abort 不影响父 |
| `getAppState` | 包装设置 `shouldAvoidPermissionPrompts: true` | 后台子 agent 不需要弹出权限提示 |
| `setAppState` | **no-op**（默认） | 防止子 agent 修改父级状态 |
| `contentReplacementState` | **克隆** | cache 共享需要相同的 tool_use_id 决策 |
| `queryTracking` | 新 chainId，depth+1 | 追踪嵌套深度 |
| `options` | 共享或覆盖 | 可传入自定义 tools、model |
| `setResponseLength` | **no-op**（默认） | 子 agent 不贡献父级响应度量 |
| `setInProgressToolUseIDs` | **no-op** | 不影响父级 UI |
| `updateAttributionState` | **共享** | 纯函数（prev→next），安全 |

**可选的共享模式**（通过 `SubagentContextOverrides`）：

```typescript
shareSetAppState: true,       // 交互式子 agent
shareSetResponseLength: true, // 贡献响应度量
shareAbortController: true,   // 与父级同生共死
```

### 3.3 `runForkedAgent()`（第 489-626 行）

通用的 fork agent 执行引擎，被多个子系统共享：

```typescript
const initialMessages = [...forkContextMessages, ...promptMessages]
```

执行流程：
1. 用 `createSubagentContext()` 创建隔离上下文
2. 合并 `forkContextMessages + promptMessages` 作为初始消息
3. 调用 `query()` 驱动 LLM 循环（复用父级 systemPrompt/userContext/systemContext）
4. 按 message 类型（`stream_event`、`stream_request_start`、`assistant`/`user`/`progress`）处理结果
5. 记录 sidechain transcript
6. `finally` 块释放：`readFileState.clear()`、`initialMessages.length = 0`
7. 计算 `cacheHitRate` 并记录 `tengu_fork_agent_query` 事件

**重要**：不调用 `filterIncompleteToolCalls`，因为会删除部分 tool_use → 导致 API 400。

---

## 四、AgentTool.tsx 中的 Fork 路径完整流程

### 4.1 请求处理链路

```
用户调用 Agent(prompt="...")
  ↓
AgentTool.call() 第 322-335 行
  ├─ 判断 isForkPath (subagent_type 省略)
  ├─ 递归保护检查 (querySource + isInForkChild)
  ├─ 选择 FORK_AGENT
  ├─ useExactTools = true
  ↓
第 484-512 行：构建 Fork 消息
  ├─ forkParentSystemPrompt = toolUseContext.renderedSystemPrompt（父级已渲染的 system prompt）
  ├─ promptMessages = buildForkedMessages(prompt, assistantMessage)
  └─ 线程化父级精确 tool 数组
  ↓
第 603-636 行：构建 runAgentParams
  ├─ override.systemPrompt = forkParentSystemPrompt
  ├─ forkContextMessages = toolUseContext.messages（父级全部对话）
  ├─ availableTools = toolUseContext.options.tools（父级精确 tool 列表）
  └─ useExactTools = true
  ↓
runAgent.ts: 接收 forkContextMessages
  ├─ 插入 forkContextMessages 到 initialMessages 前部
  └─ 用于缓存共享的 cache key 一致
```

### 4.2 runAgent.ts 中的 fork 支持

`runAgent.ts` 接收 `forkContextMessages` 参数（第 629 行），将其注入到 `initialMessages` 前部：

```typescript
// runAgent.ts 第 307 行附近
// 当提供 forkContextMessages 时，[forkContextMessages, promptMessages] 构成初始消息
```

以及 `useExactTools` 关键标志：

- **`useExactTools = true`** → 使用父级精确 tool 列表（而非重新解析）
- 继承父级的 `thinkingConfig`（cache key 组成部分）
- `isNonInteractiveSession` 继承

### 4.3 异步 Fork（所有 agent 被强制异步）

当 `isForkSubagentEnabled()` 为 true 时，**所有** agent spawn 都被强制异步：

```typescript
const forceAsync = isForkSubagentEnabled();
```

通过 `registerAsyncAgent()` + `runAsyncAgentLifecycle()` 实现后台执行，配合 `<task-notification>` UI 交互模型。子 agent 完成后自动通知用户。

---

## 五、与普通子 agent 的关键对比

| 维度 | 普通子 agent (subagent_type指定) | Fork 子 agent (subagent_type省略) |
|------|------|------|
| System Prompt | agent 自带的 `getSystemPrompt()` | **父级已渲染的 system prompt 字节** |
| Tools | 从 agent 定义 `tools:` 解析 | **父级精确 tool 数组** |
| 上下文 | 只含当前 prompt | **父级全部对话历史** |
| Cache | 独立 cache key，新 prefix | **共享父级 prompt cache，~50% 输入 token 节省** |
| Thinking | disabled | **继承父级 thinkingConfig** |
| 权限模式 | agent 定义的 permissionMode | `bubble`（冒泡到父 terminal） |
| 触发方式 | `subagent_type`显式指定 | 省略 `subagent_type` |
| Model | agent 定义或 `model`参数 | **inherit（与父级相同）** |

---

## 六、Token 节省量化分析

```
假设父对话：
- system prompt: 800 tokens（包括 tools 定义、CLAUDE.md、skills 等）
- 用户上下文: 400 tokens
- 对话历史（messages prefix）: 4000 tokens
- 工具定义: 600 tokens

无 fork 的普通子 agent 每次调用:
  input_tokens = 800 + 400 + 600（自己的 tools）+ query_tokens
               = 1800 + query_tokens

fork 子 agent 每次调用:
  cache_read_tokens = 800 (system) + 400 (userContext) + 600 (tools)
  新增 input_tokens = 4000 (forkContextMessages ≈ 完整对话)
  但前 1800 tokens = cache HIT！实际付费: 1800*0.1 + 4000*full
                      ≈ 节省了 1800 tokens 的每次计算费用

对于多次 fork（并行子 agent 场景），节省更显著：
  第1个 fork: 写 cache（cache_creation）
  第2-N个 fork: 全部 cache hit，仅新增的 forkContextMessages 部分全价
```

---

## 七、边角案例与陷阱处理

### 7.1 AutoCompact 兼容性

AutoCompact 重写消息内容，会删除 fork 模板中的 `FORK_BOILERPLATE_TAG`。因此递归检测使用双重防护：
1. **`querySource`**（第 694 行）：设置在 `context.options` 上，autoCompact 不碰
2. **`isInForkChild()`**（消息扫描）：作为 fallback

### 7.2 GrowthBook 状态不一致

fork 时 threading `renderedSystemPrompt`（字节级），但如果 GrowthBook 热→冷状态变化，fallback 路径重新获取的 system prompt 可能不同，导致 cache miss。

### 7.3 Worktree 隔离兼容

fork + worktree 时，注入额外的 `buildWorktreeNotice()` 消息，告知子 agent 将父级路径翻译到 worktree 路径。

### 7.4 Sidechain Transcript

fork agent 的执行过程被记录为 sidechain transcript，不与主对话混合，但可通过 `agentId` 追踪。`runForkedAgent` 支持 `skipTranscript` 选项用于临时性 fork 操作（如 speculation）。

---

## 八、可借鉴到 OpenClaw / Hermes 的亮点

### P0：context 继承机制

**核心思路**：子 agent 执行时复制父 agent 的对话上下文（`forkContextMessages`），配合 `CacheSafeParams` 确保 API 请求前缀一致。

**Hermes 落地方式**：在 `delegate_task`/子 agent 中增加 `inherit_context: true` 参数，当启用时注入当前对话的 history messages + 工具定义到子 agent 的初始消息前部。

### P0：CacheSafeParams 设计

将 **system prompt + user context + system context + tools definition + thinking config** 组合为不可变结构，所有 fork 共享。Hermes 中可将此映射到 provider 级别的缓存控制。

### P1：子 agent 上下文隔离（createSubagentContext 模式）

明确的"默认隔离 + 可选共享"的上下文创建模式——全部 mutable state 克隆/置空，immutable state 共享。每个 Hermes 子 agent 获得完全隔离的运行时环境，互不污染。

### P1：占位符统一化

所有 fork 子 agent 使用**完全一致的 tool_result 占位符文本**最大化 cache 共享。对于并行子 agent 任务，这一点尤为重要。

### P2：递归 fork 防护

双重检测机制（options 不可变标记 + 消息内容扫描），防止 fork-in-fork 无限递归。

### P2：fork 消息约束模板

> fork 子 agent 收到的指令包含严格的输出格式约束（Scope → Result → Key files → Issues），确保其输出结构化和可消费。
