# OpenClaw 配置优化方案

> 参照 Claude Code 5 层安全防御模型，对当前 OpenClaw 配置进行增强
> 基于 `/home/agentuser/.openclaw/openclaw.json` 当前快照

---

## 🔍 当前配置审计

### ✅ 好的地方

- 多 Agent 隔离（3 个独立 workspace）✅
- 最强会话隔离（`dmScope: per-account-channel-peer`）✅
- A2A 跨 agent 通信已开启 ✅
- 死循环防护（`maxPingPongTurns: 3`）✅
- 插件 entries 显式注册 ✅

### ⚠️ 可改进的地方

| # | 问题 | 风险 |
|---|------|------|
| 1 | ❌ `qqbot` 通道同时有 `accounts` 格式 + 顶层 `appId`/`clientSecret` | 冗余配置，容易不一致 |
| 2 | ❌ 无 `security` 配置段 | 命令执行缺乏安全防护 |
| 3 | ❌ 无只读命令白名单 | 任何命令都需 LLM 自行判断安全性 |
| 4 | ❌ 无审核日志 | 无法追溯执行历史 |
| 5 | ❌ A2A 无空闲超时 | 子 agent 可能长期占用资源 |
| 6 | ❌ `DEEPSEEK_API_KEY` 暴露在配置中 | 密钥以明文存储 |
| 7 | ⚠️ 无插件工具级权限声明 | 所有插件工具一视同仁 |

---

## 📋 优化方案

### 方案一：安全增强配置（推荐）

在原配置基础上新增 `security` 段，补上缺失的安全能力：

```json5
{
  // ... 已有配置不变 ...

  // ★ 新增：安全配置段
  "security": {
    // 只读命令白名单（自动放行，零 AI 延迟）
    "readOnlyCommands": [
      "ls", "cat", "head", "tail",
      "pwd", "whoami", "which", "date", "echo",
      "git", "gh", "rg", "grep", "find",
      "python3 --version", "node --version",
      "curl -I", "curl --version",
      "df", "du", "free", "uname", "uptime",
      "journalctl", "systemctl status",
      "openclaw", "hermes"
    ],
    // 危险路径保护（写入这些路径需额外确认）
    "protectedPaths": [
      "~/.ssh/*",
      "~/.gitconfig",
      "~/.bashrc",
      "~/.zshrc",
      "~/.openclaw/*",
      "~/.hermes/config.yaml",
      "/etc/passwd",
      "/etc/shadow",
      "/etc/sudoers"
    ],
    // 命令风险级别
    "commandRiskLevels": {
      "rm": "confirm",
      "rmdir": "confirm",
      "dd": "confirm",
      "chmod": "confirm",
      "chown": "confirm",
      "mkfs": "block",
      "fdisk": "block",
      ">:": "notify",
      ">": "notify",
      "sudo": "confirm",
      "su": "confirm",
      "passwd": "confirm"
    }
  },

  // ★ 新增：审核日志
  "audit": {
    "enabled": true,
    "logPath": "~/.openclaw/audit.log",
    "logLevel": "info",      // debug | info | warn | error
    "logCommands": true,      // 记录所有终端命令
    "logFileAccess": false,   // 是否记录文件读取（日志量大，可选）
    "maxLogSize": 10485760    // 10MB 轮转
  },

  // ★ 新增：A2A 空闲超时
  "session": {
    // ... 已有配置 ...
    "agentToAgent": {
      "maxPingPongTurns": 3,
      "idleTimeout": 300      // 子 agent 空闲 300 秒自动回收
    }
  }
}
```

### 方案二：清理冗余配置

当前 `qqbot` 通道同时存在 `accounts.default` 和顶层 `appId`/`clientSecret`：

```json5
"qqbot": {
  "enabled": true,
  "dmPolicy": "open",
  "markdownSupport": true,
  "allowFrom": ["*"],
  "accounts": {
    "default": { "appId": "1903865107", "clientSecret": "SDy..." },
    "bot-a":   { "appId": "102840353",  "clientSecret": "ziR..." },
    "bot-b":   { "appId": "1903858153", "clientSecret": "667..." }
  },
  // ⚠️ 这两行应删除：有 accounts 时顶层不再需要
  // "appId": "1903865107",
  // "clientSecret": "SDyjUG2oaM8uhUH4reRF3rfTH5ujYNC1"
}
```

### 方案三：通道级权限细化

不同通道可设置不同的安全级别：

```json5
{
  "channels": {
    "feishu": {
      "enabled": true,
      "dmPolicy": "open",
      "allowFrom": ["*"],
      "security": {
        "readOnly": false,            // 飞书允许执行命令
        "readOnlyCommands": []        // 不特别限制
      }
    },
    "qqbot": {
      "enabled": true,
      "dmPolicy": "open",
      "markdownSupport": true,
      "allowFrom": ["*"],
      "security": {
        "readOnly": false,
        "readOnlyCommands": ["ls", "cat", "python3 --version"]  // QQ 上只允许读命令
      }
    }
  }
}
```

### 方案四：敏感信息隔离

当前 API Key 直接写在配置文件里。建议用环境变量注入：

```json5
{
  "env": {
    "vars": {
      // 只保留非敏感配置
      "WEATHER_API_KEY": "7e48217116007ae69a72f2e315decfa7"
    }
  }
}
```

从系统环境变量读取敏感密钥（OpenClaw 启动时读取）：
```bash
# 在 systemd service 或启动脚本中加载
export DEEPSEEK_API_KEY="sk-xxx"
export GITHUB_TOKEN="ghp_xxx"
export ARK_API_KEY="ark_xxx"
openclaw gateway run
```

---

## 🔧 执行计划

### 立即可以做的（低风险）

1. **删除冗余 `appId`/`clientSecret`** — 只需去掉顶层重复字段
2. **补充 `security.readOnlyCommands`** — 纯配置变更，不影响运行
3. **补充 `audit` 日志配置** — 新增字段，无副作用

### 需要验证的（中风险）

4. **`protectedPaths`** — 需确认 OpenClaw 的工具是否支持路径拦截
5. **`commandRiskLevels`** — 需在 agent system prompt 中注入

### 需要开发支持（高风险）

6. **通道级安全策略** — 需要 OpenClaw 插件支持 `security` 配置段
7. **敏感信息隔离** — 需要确认 OpenClaw 是否支持从系统环境变量读取

---

## ✅ 推荐优先操作

```bash
# 1. 备份当前配置
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.optimization-bak

# 2. 清理冗余字段
# 删除 qqbot 通道下的顶层 appId/clientSecret

# 3. 增加安全配置
# 在配置文件末尾、tools 之前添加 security 段

# 4. 验证 JSON 合法性
python3 -m json.tool ~/.openclaw/openclaw.json > /dev/null && echo "✅ JSON OK" || echo "❌ JSON 语法错误"

# 5. 重启网关
openclaw gateway restart

# 6. 验证
openclaw gateway health
openclaw channels status --json
```
