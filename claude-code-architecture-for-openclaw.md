# Claude Code 架构精华 — OpenClaw 参考指南

> 基于 Claude Code v2.1.88 泄漏源码分析（1,888 个 TS/TSX 源文件，35MB 源码树）
> 提炼对 OpenClaw 网关有直接借鉴价值的架构模式与工程实践
> 整理时间：2026-05-06

---

## 目录

1. [总体架构对比](#1-总体架构对比)
2. [权限与安全模型深度分析](#2-权限与安全模型深度分析)
3. [多智能体编排（Swarm / A2A）](#3-多智能体编排)
4. [工具系统与插件架构](#4-工具系统与插件架构)
5. [Skills 系统对比](#5-skills-系统对比)
6. [MCP 集成模式](#6-mcp-集成模式)
7. [工程原则与反模式](#7-工程原则与反模式)
8. [附录：关键术语对照表](#8-附录)

---

## 1. 总体架构对比

### Claude Code 架构

```
main.tsx（入口）
  │
  ├── CLI 参数解析 (yargs + commander)
  │
  ├── Ink Root (React 终端渲染)
  │     ├── REPL 主界面
  │     ├── 消息列表 (虚拟滚动)
  │     ├── Prompt 输入
  │     └── 双屏模式 (alt/main)
  │
  ├── Tools (40+)          ← 工具层
  ├── Commands (87+)       ← 命令层
  ├── Components (300+)    ← UI 组件层
  ├── Services (130+)      ← 服务层
  └── Utils (540+)         ← 基础设施层
```

### OpenClaw 架构（推断）

```
openclaw.json（配置）
  │
  ├── Gateway (WebSocket/HTTP)
  │     ├── 通道层 (feishu/qqbot/telegram)
  │     ├── 路由层 (bindings → agents)
  │     └── 会话层 (dmScope 隔离)
  │
  ├── Agent 运行时
  │     ├── Workspace (记忆/会话/文件)
  │     ├── Tools (插件)
  │     └── LLM API 调用
  │
  └── Skills 系统
        └── SKILL.md 热加载
```

### 关键差异

| 维度 | Claude Code | OpenClaw |
|------|-------------|----------|
| 运行环境 | 终端 (TTY) | WebSocket 网关 |
| 用户交互 | 直接键盘输入 | 多通道消息转发 |
| UI 层 | Ink + Yoga 渲染 | ❌ 无（纯 API） |
| 架构复杂度 | 512K 行 TS | 轻量级网关 |
| 插件系统 | 内置 + MCP | NPM 插件 + Plugin entries |

---

## 2. 权限与安全模型深度分析

### Claude Code 的 6 种权限模式

Claude Code 的安全不是单一开关，而是 **6 种权限模式 × 多层防御** 的组合：

| 模式 | 描述 | 用途 |
|------|------|------|
| `AcceptAll` | 自动批准所有操作 | 信任环境 |
| `AcceptCommandsOnly` | 只自动批准列出的命令 | 脚本运行 |
| `AcceptAllWithAdmin` | 批准所有且自动管理依赖 | 全自动 |
| `AcceptCommandsOnlyWithAdmin` | 批准命令 + 自动装依赖 | 半自动 |
| `ClassifyByAI` | AI 自动分类风险（默认模式） | 安全推荐 |
| `Interactive` | 全部询问用户 | 高安全 |

### 安全防御链

```
┌─────────────────────────────────────────────────────────┐
│                   用户输入                                │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│ Layer 1: Shell 命令解析（AST 级别）                      │
│   - @orhan/tiny-command-parser 解析命令结构               │
│   - 识别命令类型、参数、管道、重定向                       │
│   - 危险模式检测：rm -rf /、dd if=/dev/zero、fork bomb    │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ Layer 2: 只读命令白名单                                  │
│   - 白名单命令自动放行（无需 AI 判断，零延迟）              │
│   - 白名单：ls, cat, head, tail, echo, pwd, whoami,      │
│     date, git, gh, rg, grep, find, which, type,          │
│     python3 --version, node --version 等               │
│   - 只读检测：不写文件、不改系统、不网络请求                │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ Layer 3: AI 风险分类器                                   │
│   - 把命令发给 LLM 快速分类（非用户对话模型）              │
│   - 输出标签：safe / dangerous / unknown                │
│   - 带理由："rm -rf /" → dangerous (删除根目录)          │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ Layer 4: 用户确认弹窗                                    │
│   - dangerous / unknown → 弹窗确认                       │
│   - 显示完整命令 + 风险说明                              │
│   - 超时自动拒绝                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ Layer 5: 运行时危险文件保护                               │
│   - /etc/shadow, /etc/passwd, /etc/sudoers              │
│   - ~/.ssh/*, ~/.gitconfig, ~/.bashrc, ~/.zshrc         │
│   - /boot/*, /dev/sda*                                  │
│   - 写入这些文件的操作被拦截（即使通过了前面 4 层）         │
└─────────────────────────────────────────────────────────┘
```

### 对 OpenClaw 的启示

OpenClaw 当前只有 `dmPolicy` + `allowFrom` 两层控制：

```
来源 IP → dmPolicy → 放行
```

建议增加的能力：

1. **命令黑名单配置**
   ```json5
   {
     "security": {
       "blockedCommands": ["rm -rf /", "dd if=/dev/zero", "chmod -R 777 /"],
       "blockedPatterns": ["mkfs*", "fdisk*", "dd*"]
     }
   }
   ```

2. **只读通道模式**
   ```json5
   {
     "channels": {
       "qqbot": {
         "readOnlyMode": true,   // 只能读文件、搜索、查询，不能写入或执行
         "readOnlyCommands": ["ls", "cat", "grep", "python3 --version"]
       }
     }
   }
   ```

3. **审核日志**
   ```json5
   {
     "audit": {
       "logAllCommands": true,
       "logPath": "~/.openclaw/audit.log"
     }
   }
   ```

---

## 3. 多智能体编排

### Claude Code Swarm 系统

#### 架构

```
┌───────────────────────┐
│    队长 Agent          │ ← 与用户对话的 main agent
│  (main session)       │
└──────────┬────────────┘
           │
           ├── sessions_spawn() → 队友 Agent 1 (tmux pane)
           ├── sessions_spawn() → 队友 Agent 2 (iterm2 tab)
           └── sessions_spawn() → 队友 Agent 3 (新进程)
                                    │
                                    ▼
                              ┌──────────┐
                              │ 队友 Agent │ ← 权限继承自队长
                              │           │ ← git worktree 隔离
                              │ 独立会话   │ ← 结果自动通知队长
                              └──────────┘
```

#### 三种后端

| 后端 | 平台 | 特点 |
|------|------|------|
| tmux | macOS/Linux | 终端复用，无需新窗口 |
| iTerm2 | macOS | 新 tab，GUI 交互 |
| In-Process | 全平台 | 同进程子线程，快速轻量 |

#### 核心行为

1. **权限级联** — 队友 Agent 自动继承队长的权限模式
2. **结果汇报** — 完成任务后自动通知队长（消息体含输出摘要）
3. **空闲超时** — 队友超过 5 分钟无活动自动结束
4. **死循环防护** — 最多 3 轮互相调用（`maxPingPongTurns: 3`）
5. **工作隔离** — 代码仓库任务用 git worktree 隔离，其他任务用临时目录

### OpenClaw A2A 对比

| 能力 | Claude Code Swarm | OpenClaw A2A |
|------|------------------|-------------|
| 子 agent 派生 | `sessions_spawn(agentId)` | `sessions_spawn(agentId)` ✅ |
| 多 agent 定义 | 动态派生 | `agents.list` 显式定义 ✅ |
| 权限级联 | 自动继承队长 | ❌ 无 |
| 结果自动通知 | 队友完成后通知队长 | ⚠️ QQ Bot 无 hook |
| 空闲超时 | 5 分钟自动结束 | ❌ 未知 |
| 死循环防护 | `maxPingPongTurns: 3` | OpenClaw 原生支持 ✅ |
| 工作隔离 | git worktree / 临时目录 | 独立 workspace 目录 ✅ |

### 改进建议

#### 1. 增加权限级联

在 bindings 中增加权限继承标记：

```json5
{
  "bindings": [
    {
      "agentId": "agent-bot-a",
      "match": { "channel": "qqbot", "accountId": "bot-a" },
      "inheritPermissions": true   // 继承调度者的通道权限
    }
  ]
}
```

#### 2. 飞书 Subagent Hooks（需要 OpenClaw 插件开发支持）

飞书通道可增加事件回调：

```typescript
// subagent 完成时自动通知飞书用户
plugin.on('subagent_ended', (event) => {
  const { agentId, result, parentSession } = event;
  feishu.sendMessage(parentSession.chatId, `🧑‍💻 ${agentId} 完成任务：\n${result.summary}`);
});
```

#### 3. 增加空闲超时配置

```json5
{
  "session": {
    "agentToAgent": {
      "maxPingPongTurns": 3,
      "idleTimeout": 300    // 子 agent 空闲 300 秒自动结束
    }
  }
}
```

---

## 4. 工具系统与插件架构

### Claude Code 的 40+ 工具

每种工具是一个独立目录，包含：

```
tools/
├── BashTool/           ← Shell 执行
│   ├── index.ts        ← 工具实现
│   ├── prompt.ts       ← 使用提示词（注入 system prompt）
│   ├── render.tsx      ← UI 渲染（React 组件）
│   └── permissions.ts  ← 权限定义
├── FileEditTool/
│   ├── index.ts
│   ├── prompt.ts
│   ├── render.tsx
│   └── permissions.ts
└── ...
```

### 工具注册模式

每个工具注册时包含：

```typescript
interface ToolDefinition {
  name: string;           // 工具名，如 "Bash"
  description: string;    // 工具描述（给 LLM 看）
  parameters: ZodSchema;  // 参数模式（Zod v4 类型验证）
  prompt?: string;        // 注入 system prompt 的提示词
  permission: PermissionLevel;  // 需要的权限级别
  render?: Component;      // 终端 UI 渲染组件
}
```

### 值得 OpenClaw 借鉴的设计

1. **工具 + 提示词分离** — 每个工具有独立的 `prompt.ts`，描述如何使用该工具，在对话中被注入 system prompt。这样 LLM 能更好地理解工具能力。

2. **工具级权限** — 每个工具定义自己的 `permission` 级别，而非一刀切。OpenClaw 插件也可以定义：
   ```json5
   {
     "tools": {
       "bash": { "permission": "confirm" },    // 执行命令需确认
       "read_file": { "permission": "free" },   // 读文件自由
       "write_file": { "permission": "interactive" } // 写文件必须交互
     }
   }
   ```

3. **Zod 类型验证** — 所有工具参数用 Zod schema 校验，OpenClaw 插件也可以引入类型安全

---

## 5. Skills 系统对比

### Claude Code Skills

| 特性 | 详细说明 |
|------|---------|
| **热重载支持** | 运行时 `skill add/remove/list` 无需重启 |
| **元能力** | `skillify` 命令让 AI 自行提炼工作流为技能 |
| **多来源** | 文件系统 / 内置 / MCP 服务器 / 远程 Git |
| **条件加载** | feature flag 控制，按需加载 |
| **分层注册** | 内置 → 配置 → 运行时，高优先级覆盖低 |

### OpenClaw Skills 现状

OpenClaw 通过 `~/.hermes/skills/` 目录下的 SKILL.md 文件热加载，已经支持：

- ✅ 热重载（文件变化自动生效）
- ✅ 分类组织（`devops/`, `creative/` 等子目录）
- ✅ 触发条件（`trigger` 元数据）
- ✅ 引用文件（`references/`, `scripts/`, `templates/`）

### 改进潜力

| 潜力方向 | 当前状态 | Claude Code 参考 |
|---------|---------|-----------------|
| **元能力** | ❌ 无 | `skillify` 让 AI 自行提炼技能 |
| **条件加载** | ❌ 加载全部 | 按 channel/agent 按需加载 |
| **远程仓库** | ❌ 无 | Git 远程 + MCP 自动同步 |
| **版本管理** | ⚠️ 手动 | 内置版本冲突检测 |
| **测试框架** | ❌ 无 | 技能可附带测试用例 |

---

## 6. MCP 集成模式

### Claude Code 的 MCP 架构

```
┌──────────────────────────────────────┐
│            MCP Client                 │
│                                      │
│  ┌──────────────┐  ┌──────────────┐  │
│  │  传输层       │  │  认证层       │  │
│  │  ┌────────┐  │  │  ┌────────┐  │  │
│  │  │ stdio  │  │  │  │ OAuth  │  │  │
│  │  │ HTTP   │  │  │  │ PKCE   │  │  │
│  │  │ WS     │  │  │  │ XAA    │  │  │
│  │  │ SSE    │  │  │  └────────┘  │  │
│  │  │ IPC    │  │  │              │  │
│  │  │ Pipe   │  │  │              │  │
│  │  └────────┘  │  │              │  │
│  └──────────────┘  └──────────────┘  │
│                                      │
│  ┌──────────────────────────────┐    │
│  │      工具注册中心              │    │
│  │  发现 → 注册 → 暴露给 agent  │    │
│  └──────────────────────────────┘    │
└──────────────────────────────────────┘
```

### OpenClaw 的 MCP 现状

OpenClaw 的 `plugins.entries` 是简化版 MCP：

```json5
{
  "plugins": {
    "entries": {
      "deepseek": { "enabled": true },   // 模型提供者
      "feishu": { "enabled": true },     // 通道插件
      "qqbot": { "enabled": true }       // 通道插件
    }
  }
}
```

### 改进建议

1. **增加 tool list 端点** — 每个插件注册时暴露其工具列表，使 agent 可从 `/api/tools` 发现所有可用工具
2. **插件级认证** — 每个插件可有自己的认证配置（当前所有插件共享 `env.vars`）
3. **传输层抽象** — 把通道连接抽象为统一 Transport 接口：WebSocket / Webhook / HTTP Poll

---

## 7. 工程原则与反模式

### 正面原则

#### Fail Open（故障开放）

Claude Code 全线采用 Fail Open 策略：
- 远程配置服务不可用 → 使用本地缓存继续运行
- AI 分类器超时 → 默认安全放行（白名单命令）或降级到用户确认
- MCP 服务器断开 → 已注册的工具继续可用

**对 OpenClaw：** 当一个通道离线（如 QQ Bot 断连），不应影响其他通道和 Agent 运行。当前架构符合这一原则。

#### 延迟启动协调

Claude Code 的 Services 层使用 `initialize → load → waitFor` 三步模式：
```
1. initialize() — 注册资源、分配 ID
2. load() — 拉取远程数据、建立连接
3. waitFor() — 阻塞直到前置依赖就绪
```

**对 OpenClaw：** 插件启动也可采用此模式，避免通道未就绪时 Agent 就接受消息。

#### 原子写入

Claude Code 使用 `temp → datasync → rename` 的原子写入模式：
```
写入 → temp file → fsync → rename → 完成
```

**对 OpenClaw：** workspace 中的文件写入应该原子化，避免写入中断导致文件损坏。

#### 类型安全

Claude Code 全库使用 Zod v4 做运行时类型验证：
- 工具参数：`z.object({ path: z.string(), content: z.string() })`
- API 响应：`z.array(z.object({ id: z.string(), ... }))`
- 配置验证：首次加载时验证整棵配置树

**对 OpenClaw：** OpenClaw 的 JSON5 配置文件可用 Zod schema 验证，启动时提前报错而非运行时崩溃。

### 反模式（需要避免）

| 反模式 | Claude Code 的教训 | OpenClaw 的对应 |
|--------|-------------------|-----------------|
| **安全单层防御** | 必须有 5 层 | 当前只有 2 层，需加固 |
| **工具不设权限** | 每个工具单独定义权限 | 插件工具应带权限声明 |
| **启动串行化** | 同时启动多个服务 | 插件加载可并行 |
| **无超时机制** | 长命令自动后台化 | 终端命令应有超时 |
| **配置无校验** | Zod schema 校验配置 | JSON5 需运行时校验 |

---

## 8. 附录

### 关键术语对照表

| Claude Code 术语 | OpenClaw 对应 | 说明 |
|-----------------|--------------|------|
| Tool | Plugin | 可执行能力的单元 |
| Skill | Skill | 工作流模板 / 知识包 |
| Command | ❌ 无 | Slash 命令（如 `/help`） |
| Swarm Agent | A2A Agent | 多智能体协作中的角色 |
| Session | Session | 对话上下文 |
| Workspace | Workspace | 文件/记忆存储目录 |
| MCP Server | Plugin Entry | 外部能力提供者 |
| Permission Mode | dmPolicy | 访问控制策略 |

### 文件索引

```
~/hermes/anthropic/claude-code-source/
└── source/src/
    ├── tools/          ← 40+ 工具实现（最值得学习的目录）
    ├── commands/       ← 87+ Slash 命令
    ├── components/     ← 300+ Ink 组件
    ├── services/       ← 130+ 服务
    ├── utils/          ← 540+ 工具函数
    └── main.tsx        ← 入口

~/hermes/anthropic/claude-code-architecture-for-openclaw.md  (本文件)
```

### 相关 Skill

```bash
# 加载此分析对应的 skill
skill_view(name="claude-code-architecture-for-openclaw")
```

---

> 本文档由 AI 分析 Claude Code v2.1.88 泄漏源码后整理，
> 仅供学习参考，不包含任何原项目的敏感凭证或专有代码片段。
