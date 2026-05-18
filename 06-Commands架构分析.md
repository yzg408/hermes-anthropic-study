# Claude Code Commands 架构分析

> 基于 Claude Code v2.1.89 源码分析  
> 分析日期: 2026-05-10

---

## 一、架构总览

Claude Code 的命令系统是一个**可扩展、懒加载、多来源**的指令执行框架。整个架构围绕统一的 `Command` 复合类型构建，支持三种执行模式，六种来源渠道，并通过多层过滤机制确保命令的可用性和安全性。

### 架构层次

```
┌─────────────────────────────────────────────────────┐
│                    用户输入 /xxx                      │
└──────────────────┬──────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────┐
│              getCommands(cwd) 入口函数                │
│                                                     │
│  1. loadAllCommands(cwd) [memoized, lazy]            │
│     ├─ 内置命令 (COMMANDS 数组, 80+)                 │
│     ├─ 磁盘技能 (skillDirCommands, 从文件加载)        │
│     ├─ 插件命令 (pluginCommands)                     │
│     ├─ 插件技能 (pluginSkills)                       │
│     ├─ 捆绑技能 (bundledSkills)                     │
│     ├─ 内置插件技能 (builtinPluginSkills)            │
│     └─ 工作流命令 (workflowCommands)                  │
│                                                     │
│  2. 过滤管道                                         │
│     ├─ meetsAvailabilityRequirement()  [auth检查]     │
│     └─ isCommandEnabled()              [feature flag] │
│                                                     │
│  3. 动态技能插入 (getDynamicSkills)                   │
│     └─ 去重后插入到插件和内置命令之间                  │
└──────────────────┬──────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────┐
│                命令调度与执行                          │
│                                                     │
│  PromptCommand  → getPromptForCommand → 注入对话     │
│  LocalJSXCommand → load() → call() → Ink 渲染        │
│  LocalCommand    → load() → call() → 返回文本结果     │
└─────────────────────────────────────────────────────┘
```

### 命令来源（6 种）

| 来源 | 位置 | 特点 |
|------|------|------|
| `builtin` | `source/src/commands/` | 编译进 CLI 的核心命令，通过 `commands.ts` 注册 |
| `skills` | `.claude/skills/` 或用户配置目录 | 用户自定义的技能，从磁盘 MD/MDX 文件加载 |
| `bundled` | `source/src/skills/bundled/` | 随 CLI 发布的技能，通过 `registerBundledSkill()` 注册 |
| `plugin` | 第三方插件 | 通过插件系统安装的命令/技能 |
| `managed` | 企业托管配置 | 企业管理员统一管理的技能 |
| `mcp` | MCP 服务器 | 通过 Model Context Protocol 暴露的命令 |

---

## 二、四种命令类型详解

### 2.1 CommandBase —— 公共基础

所有命令共享的基础字段：

```typescript
type CommandBase = {
  name: string                    // 唯一标识符
  aliases?: string[]              // 别名（如 config → settings）
  description: string             // 用户可见描述
  argumentHint?: string           // 参数提示（显示为灰色）
  whenToUse?: string              // 使用场景说明
  
  // 可见性控制
  isEnabled?: () => boolean       // 运行时启用检查
  isHidden?: boolean              // 是否从自动补全隐藏
  availability?: CommandAvailability[] // 按授权环境过滤
  
  // 执行行为
  immediate?: boolean             // 跳过队列立即执行
  disableModelInvocation?: boolean // 禁止模型调用
  userInvocable?: boolean         // 允许用户输入 /xxx 调用
  isSensitive?: boolean           // 参数从历史中红action
  
  // 元数据
  version?: string
  kind?: 'workflow'               // 工作流命令标记
  loadedFrom?: string             // 来源标记
  userFacingName?: () => string   // 重写显示名
}
```

**关键设计：** `availability` 与 `isEnabled()` 分离 —— 前者是静态的授权环境检查（如 `'claude-ai'` vs `'console'`），后者是动态的运行时开关（如 feature flag、环境变量）。过滤时 `availability` 优先执行。

### 2.2 PromptCommand —— 提示词命令（技能/Slash 命令）

核心特点是**不需要 JavaScript 代码**，只要一段 prompt 文本即可定义完整行为。

```typescript
type PromptCommand = {
  type: 'prompt'
  progressMessage: string          // 执行时显示的进度消息
  contentLength: number            // 用于 token 估算
  argNames?: string[]              // 具名参数支持
  allowedTools?: string[]          // 限制可用的工具集
  model?: string                   // 指定执行模型
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  
  // 执行模式
  context?: 'inline' | 'fork'     // inline=展开到当前对话, fork=在子agent中运行
  agent?: string                   // fork 模式下使用的 agent 类型
  effort?: EffortValue             // 推理努力度
  
  // 触发器
  hooks?: HooksSettings            // 注册的 hook（shell 命令）
  paths?: string[]                 // 文件路径 glob 触发
  
  // 核心
  getPromptForCommand(
    args: string,
    context: ToolUseContext,
  ): Promise<ContentBlockParam[]>  // 生成要注入的 prompt 内容
}
```

**典型实例 —— security-review 命令：**

```typescript
// 整个命令就是一个巨大的 PromptCommand
const command: Command = {
  type: 'prompt',
  name: 'security-review',
  progressMessage: 'reviewing code for security issues',
  source: 'builtin',
  allowedTools: ['Bash', 'Read', 'Glob', 'Grep', 'LS', 'Task'],
  getPromptForCommand: async (args, context) => {
    // 解析 frontmatter 获取配置
    // 执行 shell 命令获取 git diff
    // 返回构造好的审查 prompt
  }
}
```

**关键设计模式：**
- 通过 `frontmatter` 声明元数据（allowed-tools, description 等）
- `allowedTools` 字段精细控制模型可用的工具
- `context: 'fork'` 允许在独立子 agent 中运行，避免干扰主会话
- 纯 prompt 定义使得**自定义技能无需写一行 JavaScript**

### 2.3 LocalJSXCommand —— React 组件命令

返回 React 组件树，由 Ink 渲染到终端。这是最强大和最常见的命令类型。

```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<{
    call: (
      onDone: LocalJSXCommandOnDone,
      context: LocalJSXCommandContext,
      args: string,
    ) => Promise<React.ReactNode>
  }>
}
```

**onDone 回调：** 命令完成后调用，控制后续行为：

```typescript
type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: 'skip' | 'system' | 'user'  // 显示方式
    shouldQuery?: boolean                   // 完成后是否向模型查询
    metaMessages?: string[]                 // 模型可见但隐藏的消息
    nextInput?: string                      // 自动输入
    submitNextInput?: boolean               // 自动提交
  },
) => void
```

**典型实例 —— session 命令：**

```typescript
const session = {
  type: 'local-jsx',
  name: 'session',
  aliases: ['remote'],
  description: 'Show remote session URL and QR code',
  isEnabled: () => getIsRemoteMode(),
  get isHidden() { return !getIsRemoteMode() },
  load: () => import('./session.js'),  // 懒加载 session.tsx
}
```

### 2.4 LocalCommand —— 纯逻辑命令

最轻量的命令类型——不涉及 UI 渲染，只返回文本结果。

```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean   // 是否支持非交互模式
  load: () => Promise<{
    call: (args: string, context: ToolUseContext) => Promise<LocalCommandResult>
  }>
}

// 返回结果类型
type LocalCommandResult =
  | { type: 'text'; value: string }         // 文本输出
  | { type: 'compact'; compactionResult; displayText? }  // 上下文压缩
  | { type: 'skip' }                        // 静默执行
```

**典型实例 —— version 命令：**

```typescript
const version = {
  type: 'local',
  name: 'version',
  description: 'Print the version this session is running',
  isEnabled: () => process.env.USER_TYPE === 'ant',
  supportsNonInteractive: true,
  load: () => Promise.resolve({
    call: async () => ({
      type: 'text',
      value: `${MACRO.VERSION} (built ${MACRO.BUILD_TIME})`
    })
  }),
}
```

### 四种类型对比

| 维度 | PromptCommand | LocalJSXCommand | LocalCommand |
|------|:---:|:---:|:---:|
| 需要 JS 代码 | ❌ | ✅ | ✅ |
| 终端 UI 渲染 | ❌ | ✅ (Ink) | ❌ |
| 返回模型 | ✅ (prompt 注入) | ✅ (onDone callback) | ✅ (文本) |
| 懒加载 | ✅ (部分) | ✅ (import()) | ✅ (import()) |
| 典型行数 | 50-250 | 100-500 | 20-120 |
| 最复杂实例 | security-review (243行) | ultraplan (470行+), insights (3200行) | advisor (109行) |

---

## 三、注册机制

### 3.1 内置命令注册流程

```
每个命令子目录的 index.ts
  └─ export default { type, name, description, load } satisfies Command
  
commands.ts
  ├─ import 每个 index.ts
  ├─ memoize(() => [cmd1, cmd2, ...]) ── 懒组装为 COMMANDS 数组
  ├─ feature() 条件编译 ── 控制哪些命令进入 bundle
  └─ INTERNAL_ONLY_COMMANDS ── 内部工具命令（DCE）
```

**注册模式模板：** 每个命令目录下的 `index.ts` 文件结构高度统一：

```typescript
import type { Command } from '../../commands.js'

const plan = {
  type: 'local-jsx',
  name: 'plan',
  description: 'Enable plan mode or view the current session plan',
  argumentHint: '[open|<description>]',
  load: () => import('./plan.js'),
} satisfies Command

export default plan
```

### 3.2 Bundled Skills 注册

与内置命令不同，bundled skills 通过编程式 API 注册：

```typescript
// 在 src/skills/bundled/index.ts 中统一初始化
export function initBundledSkills(): void {
  registerUpdateConfigSkill()
  registerKeybindingsSkill()
  registerVerifySkill()
  registerDebugSkill()
  // ... 条件性注册:
  if (feature('KAIROS')) { registerDreamSkill() }
  if (feature('AGENT_TRIGGERS')) { registerLoopSkill() }
}
```

每个 skill 的注册函数内部调用：

```typescript
registerBundledSkill({
  name: 'verify',
  description: 'Run verify command',
  allowedTools: ['Bash', 'Read', 'Glob'],
  getPromptForCommand: async (args, context) => [
    { type: 'text', text: compiledPrompt }
  ],
})
```

### 3.3 懒加载机制

整个命令系统采用**两层懒加载**：

1. **类型声明层（同步）：** `index.ts` 只导出类型声明，不加载实现
2. **实现加载层（异步）：** `load: () => import('./command.js')` 在调用时才执行

对于特别大的命令（如 insights，3200行），commands.ts 还额外包装了一层：

```typescript
const usageReport: Command = {
  name: 'insights',
  type: 'prompt',
  // ... 元数据同步声明
  async getPromptForCommand(args, context) {
    const real = (await import('./commands/insights.js')).default  // 二次懒加载
    return real.getPromptForCommand(args, context)
  },
}
```

### 3.4 条件编译（Feature Flag）

通过 `bun:bundle` 的 `feature()` 函数实现 DCE（Dead Code Elimination）：

```typescript
const ultraplan = feature('ULTRAPLAN')
  ? require('./commands/ultraplan.tsx').default
  : null

const COMMANDS = memoize(() => [
  // ... 所有命令
  ...(ultraplan ? [ultraplan] : []),  // 条件性包含
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS : []),
])
```

**支持的 Feature Flags：** PROACTIVE, KAIROS, BRIDGE_MODE, VOICE_MODE, ULTRAPLAN, WORKFLOW_SCRIPTS, CCR_REMOTE_SETUP, TORCH, BUDDY, FORK_SUBAGENT, MCP_SKILLS 等。

---

## 四、生命周期

### 4.1 完整执行流程

```
用户输入 /xxx
    │
    ▼
1. 类型匹配
    ├─ 提取命令名和参数
    └─ findCommand() 匹配 name/aliases/userFacingName
    │
    ▼
2. 可用性检查
    ├─ meetsAvailabilityRequirement() → auth 环境匹配
    │   ├─ 'claude-ai' → claude.ai OAuth 用户
    │   ├─ 'console' → 直接 API key 用户
    │   └─ undefined → 所有用户
    │
    ├─ isCommandEnabled() → feature flag / 运行时开关
    │
    └─ isHidden → 自动补全隐藏
    │
    ▼
3. 类型分发
    │
    ├── PromptCommand:
    │   ├─ getPromptForCommand(args, context)
    │   │   └─ 返回 ContentBlockParam[]（prompt 文本块）
    │   └─ 注入到对话 → 模型接收并响应
    │
    ├── LocalJSXCommand:
    │   ├─ load() → Promise<{call}>
    │   ├─ call(onDone, context, args) → Promise<ReactNode>
    │   ├─ Ink 渲染 React 组件树到终端
    │   └─ onDone(result, options) 回调:
    │       ├─ display: 'skip' | 'system' | 'user'
    │       ├─ shouldQuery: boolean
    │       └─ metaMessages: string[]
    │
    └── LocalCommand:
        ├─ load() → Promise<{call}>
        ├─ call(args, context) → Promise<LocalCommandResult>
        └─ 返回 text / compact / skip
```

### 4.2 缓存策略

命令加载结果通过 `memoize()` 按 `cwd` 缓存：

```typescript
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  // 合并所有来源的命令
  return [...bundledSkills, ...skillDirCommands, ...pluginCommands, ...COMMANDS()]
})
```

缓存清除路径：
- `clearCommandMemoizationCaches()` — 清除内存命令缓存
- `clearCommandsCache()` — 全量清除（含插件和技能缓存）
- 技能搜索索引需单独清除 `clearSkillIndexCache?.()`

### 4.3 安全约束

| 机制 | 作用 |
|------|------|
| `availability` | 按授权环境过滤（claude.ai / console / 3P） |
| `isEnabled()` | 运行时 Feature Flag 开关 |
| `isSensitive` | 敏感命令参数从历史记录红action |
| `BRIDGE_SAFE_COMMANDS` | Remote Control 桥接安全白名单 |
| `REMOTE_SAFE_COMMANDS` | 远程模式安全命令集合 |
| `isBridgeSafeCommand()` | 桥接命令安全校验（local-jsx 全部拦截） |
| `allowedTools` | PromptCommand 的工具白名单 |

---

## 五、关键模式总结

### 模式 1：统一类型 + 复合分发

```
Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

所有命令共用 `CommandBase` 基础字段，通过 discriminated union (`type` 字段) 分发到不同的执行路径。这种设计使得命令列表可以统一管理，同时支持完全不同的执行语义。

### 模式 2：Index 注册器模式

每个命令目录包含一个轻量 `index.ts`，只导出类型元数据 + 懒加载声明：

```typescript
// commands/<name>/index.ts
const cmd = { type, name, description, load: () => import('./impl.js') }
export default cmd
```

- 启动时零开销（无 import 链）
- 调用时才加载实际实现
- 类型安全（`satisfies Command`）

### 模式 3：Memoized 懒组装

`COMMANDS` 通过 `memoize()` 包裹的工厂函数组装，而不是模块顶层的数组常量：

```typescript
const COMMANDS = memoize((): Command[] => [
  addDir, advisor, agents, ...
])
```

这样底层模块中的配置读取函数在调用的时刻才执行，避免了模块初始化阶段的竞态条件。

### 模式 4：条件 DCE

使用 `bun:bundle` 的 `feature()` 函数实现构建时的死代码消除。外部构建（external build）不包含实验性功能：

```typescript
const proactive = feature('PROACTIVE') || feature('KAIROS')
  ? require('./commands/proactive.js').default
  : null
```

### 模式 5：Prompt-as-Command

PromptCommand 的设计使得**自定义技能不需要编写 JavaScript**。用户只需要在 `.claude/skills/` 下放置 Markdown 文件（带 frontmatter），系统自动解析为命令：

```markdown
---
allowed-tools: Read, Bash
---
Review the test coverage of the modified files...
```

这是 Claude Code 生态可扩展性的核心。

### 模式 6：多层过滤管道

```
                    auth 过滤 → enabled 过滤 → 隐藏过滤 → 桥接安全过滤
                         │           │            │            │
所有命令 ─────────────► meetsAvailabilityRequirement ─► isCommandEnabled ─► ... ─► 可用命令列表
```

每一层独立职责，可在不同时机独立触发刷新（如 `/login` 后重新评估 availability）。

### 模式 7：多源合并 + 动态技能插入

命令来自 6 种渠道，按优先级排序并去重：

```
bundledSkills → builtinPluginSkills → skillDirCommands → workflowCommands
  → pluginCommands → pluginSkills → [dynamicSkills] → COMMANDS (内置)
```

`getDynamicSkills()` 在文件操作过程中动态发现技能，插入到插件命令和内置命令之间。

---

## 六、可借鉴点

### 6.1 适合引入到 Hermes Agent 的模式

1. **Index 注册器模式**
   - 每个命令一个独立目录，`index.ts` 只导出元数据
   - 命令实现与注册分离，零启动成本
   - 类型安全校验确保注册接口一致性

2. **三层懒加载**
   - 类型声明（同步，零开销）
   - 模块加载（异步，`import()`）
   - 对超大命令额外包装一层二次懒加载

3. **条件编译 + 运行时开关分离**
   - 构建时 DCE：`feature('FLAG') ? require(...) : null`
   - 运行时开关：`isEnabled()` 调用实际配置
   - 授权环境：`availability` 静态过滤

4. **复合 Command 类型**
   - discriminated union 统一管理多种执行语义
   - 公共字段集中在 `CommandBase`，不用重复声明
   - 新增命令类型只需扩展联合类型

5. **Memoized 懒组装**
   - `memoize()` 按 `cwd` 缓存加载结果
   - 按需缓存清除机制（分层缓存 + 独立清除接口）

### 6.2 PromptCommand 设计哲学

PromptCommand 是最值得借鉴的设计之一：

- **技能 = 数据，不是代码**：命令定义是声明式的（markdown + frontmatter）
- **零门槛扩展**：用户只要会写 markdown 就能创建技能
- **精细控制**：`allowedTools`, `context: 'fork'`, `model`, `effort` 等字段提供丰富的定制能力
- **与系统深度集成**：`hooks` 注册 shell 命令，`paths` 文件路径触发

### 6.3 安全与边界控制

- **三层过滤**（环境 → 功能 → 可见性）粒度细且职责清晰
- **桥接安全**：显式白名单机制防止远程调用泄漏终端 UI
- **来源追踪**：`loadedFrom` 字段完整记录命令来源，便于审计

### 6.4 生态扩展性

- **6 种来源渠道**使得命令系统可以随不同场景扩展
- **动态技能**允许在运行时发现和插入新命令
- **工作流命令**通过 `kind: 'workflow'` 标记与普通命令区分
- 插件系统通过 `getPluginCommands()` / `getPluginSkills()` 两路注入

---

## 附录：命令速查表

### 常用内置命令

| 名称 | 类型 | 描述 | 特殊标记 |
|------|:----:|------|:--------:|
| config | local-jsx | 打开配置面板 | aliases: settings |
| plan | local-jsx | 计划模式管理 | context-aware |
| mcp | local-jsx | MCP 服务器管理 | immediate |
| session | local-jsx | 远程会话二维码 | aliases: remote |
| skills | local-jsx | 列出可用技能 | - |
| permissions | local-jsx | 权限规则管理 | aliases: allowed-tools |
| exit | local-jsx | 退出 REPL | immediate |
| tasks | local-jsx | 后台任务管理 | aliases: bashes |
| review | prompt | PR 代码审查 | 纯 prompt 定义 |
| security-review | prompt | 安全审查 | 含 frontmatter |
| insights | prompt | 会话分析报告 | 3200行，二次懒加载 |
| clear | local | 清除对话历史 | aliases: reset, new |
| version | local | 显示版本号 | ant-only |
| advisor | local | 配置 Advisor 模型 | - |

### Feature Flag 条件命令

| 命令 | 依赖的 Feature Flag | 说明 |
|------|:-------------------:|------|
| ultraplan | ULTRAPLAN | 多智能体 CCR 编排 |
| proactive | PROACTIVE / KAIROS | 主动模式 |
| voice | VOICE_MODE | 语音模式 |
| bridge | BRIDGE_MODE | 桥接模式 |
| buddy | BUDDY | 伙伴模式 |
| fork | FORK_SUBAGENT | fork 子 agent |
| peers | UDS_INBOX | 点对点消息 |
| workflows | WORKFLOW_SCRIPTS | 工作流脚本 |
| dream | KAIROS (bundled skill) | 梦境模式技能 |
| loop | AGENT_TRIGGERS (bundled skill) | 循环执行技能 |
