# 配置参考

所有运行时配置通过项目根目录的 `.env` 文件管理，由 `MASConfig`（Pydantic `BaseSettings`）自动加载。

## 完整配置项

### 用户身份

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `MASTER_ID` | `str` | `""` | **必填**。Muika 的唯一对话对象 ID。角色被设计为 1 对 1 陪伴，她只会与你一人对话。若未设置，会尝试从 `SUPERUSERS` 环境变量中取第一个值。 |

### 模型相关

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `AGENT_MODEL` | `str`（可选） | `""` | 行动与记忆检索使用的模型配置名。留空则与核心模型共用。 |
| `SESSION_SUMMARIZE_MODEL` | `str`（可选） | `""` | 工作摘要和日记整理使用的模型配置名。留空则使用 Agent 模型。 |

### 模型选型建议

对话、行动和记忆整理使用 LLM 的侧重点不同，它们服务于同一个 Muika：

| 角色 | 推荐模型 | 选型要点 |
|------|---------|---------|
| **核心模型**（Brain） | **DeepSeek-V4 Pro (High)** <sup>1</sup> | 负责人格表达与角色扮演，对文风、情感细腻度要求极高。**避免使用 Qwen 系列** <sup>2</sup>。 |
| **工作摘要与日记模型** | 与核心模型**相同配置**或同系列较低参数模型（如 DeepSeek-V4 Flash） | 总结需要理解对话中的人设细节和情感基调，模型需与核心模型对齐——否则摘要会丢失 Muika 的语气特征。 |
| **行动模型**（Agent） | 工具调用能力强的模型，或高性价比模型 | Agent 的核心任务是**工具选择与执行**，需要较强的指令遵循和 Function Call 能力。参数太低会导致 Agent 返回结果不全面（遗漏关键信息或工具调用不完整）。 |

::: warning <sup>1</sup> DeepSeek 幻觉记忆
DeepSeek 存在**幻觉记忆**问题——模型可能在对话中凭空编造不存在的过往事件，尽管我们已通过提示工程尽量缓解，该问题仍会偶发。
:::

::: warning <sup>2</sup> Qwen 角色偏离
Qwen 的生成行为过于保守——不会主动向用户表达占有欲、除非用户明确要求否则不操作系统工具。相比 Monika/Muika 的人设，这些行为偏差属于明显的 OOC（角色偏离）。
:::

### 行动范围

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `FS_ALLOWED_PATHS` | `List[str]` | `[]` | 文件系统工具的白名单目录列表。**空列表 = 全部禁用**。示例：`["D:/Documents", "D:/Downloads"]`。路径必须使用绝对路径。 |
| `ACTION_PERMISSION` | `str` | `write` | 行动权限：`read_only`、`write` 或 `self_modify`，能力见下表。 |
| `CODE_REVIEW_MODE` | `str` | `auto` | `auto` 使用代码审查模型；`manual` 等待玩家审批。 |
| `CODE_REVIEW_MODEL` | `str`（可选） | 空 | 代码审查所用模型配置名；留空使用行动模型。 |

| 行动权限 | Muika 可以做什么 |
| --- | --- |
| `read_only` | 读取授权内容，执行审查通过的读取、搜索和计算命令 |
| `write` | 增加授权目录内的文件写入、修改和删除 |
| `self_modify` | 增加人格、技能、话题、插件修改和 Core 代码的版本工作区 |

文件目录由 `FS_ALLOWED_PATHS` 指定。普通记忆、日记和运行记录的保存不受行动权限限制。
代码审查会使用模型额度，也不提供操作系统隔离；Core 变更仍需经过工作区审查、探针与父进程提升。

### 联网搜索

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `WEB_SEARCH_PROVIDER` | `Optional[str]` | `None` | 联网搜索后端：`tavily` 或 `perplexity`（Perplexity 需使用其 Search API 的密钥）。**留空 = web_search 工具禁用**。配置后 Muika 的行动半身即可联网搜索，并结合 `fetch_web_content` 阅读来源全文。 |
| `WEB_SEARCH_API_KEY` | `str` | `""` | 搜索后端的 API 密钥。Tavily 免费档每月 1000 次；Perplexity Fast Search 为 $1/1000 次。 |

### 技能系统

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `LOAD_USER_SKILLS` | `bool` | `false` | 是否额外扫描用户级技能目录：`~/.agents/skills` 和 `~/.claude/skills`。内置技能目录 `configs/skills` 始终会被扫描。 |

### 对话行为

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `PERSONA_TEMPLATE` | `str` | `"Muika.md.jinja2"` | 默认人格模板文件名。加载自 `muika/builtin_templates/` 或自定义 `templates/` 目录。 |
| `INPUT_TIMEOUT` | `int` | `0` | 输入等待超时（秒）。Bot 端用于合并用户在短时间内连续发送的多条消息，0 表示不合并。 |
| `PLAYER_TIMEZONE` | IANA 时区名称 | Core 进程的本地时区 | 用于对话时间、问候、静默时段，以及未注明时区的新提醒。 |

在项目根目录的 `.env` 中添加 `PLAYER_TIMEZONE=Asia/Shanghai`，即可使用中国标准时间。重启 Core 后生效。时区名称无效时，Core 会报告配置错误。

带 `Z` 或 `+08:00` 等偏移量的提醒按所指定的时间触发。日记仍按 Core 进程的本地日期整理。

### 日记整理

`ENABLE_AUTO_REFLECTION=true` 默认在本地时间 05:00 后的空闲阶段整理前一天。
启动和空闲时会补做积压日期；`.reflect` 可以手动整理今天已有素材。

### 自身变更感知 {#self-change}

Muika 可在启动时察觉版本、内核和插件变化，也可观察运行时的外部插件重载。
检测先合并记录，等编辑停止后再投递感知事件；她可以回应，也可以选择沉默。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `SELF_CHANGE_AWARENESS_ENABLED` | `true` | 启用内核和插件变更感知 |
| `SELF_CHANGE_SETTLE_SECONDS` | `60` | 最后一次变更记录后，至少静默这些秒数 |
| `SELF_CHANGE_MIN_INTERVAL_SECONDS` | `300` | 两次成功感知之间的最小间隔，单位为秒 |
| `SELF_CHANGE_MAX_DEFER_SECONDS` | `86400` | 记录超过此账龄时优先投递；仍等待沉降、可用连接和维护期结束 |
| `ENABLE_PLUGIN_HOT_RELOAD` | `false` | 监听用户插件目录；开启后可在运行时感知成功的外部重载 |

她自己的修改只推进观察基线；玩家执行的插件命令重载属于已知操作。
用户覆盖的人格模板和模型配置文件不在这项感知范围内。事件与记忆流程见[架构概览](/develop/architecture#自身变更感知)。

### 路径配置

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `DATA_DIR` | `Path` | `"./data"` | 数据目录路径。存储数据库文件、连接记录等运行时数据。 |
| `PLUGINS_DIR` | `str` | `"plugins"` | 插件目录路径。Core 启动时从此目录递归加载所有 MAS 插件（`.py` 文件和包目录）。 |

### IPC 通信

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `IPC_SECRET` | `str` | `""`（自动生成） | Core 与 Bot 之间的预共享密钥。留空时 Core 启动会自动生成随机 Token 并追加写入 `.env` 文件。 |
| `CORE_WS_URL` | `str` | `"ws://127.0.0.1:8765/ws"` | Core 进程的 WebSocket 地址。Bot 通过此地址连接 Core。如果 Core 和 Bot 不在同一台机器上运行，将 `127.0.0.1` 改为 Core 所在机器的 IP。 |

### 日志

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `LOG_LEVEL` | `str` | `"INFO"` | 控制台日志阈值。INFO 显示系统活动；文件日志继续保存 DEBUG 诊断。 |
| `MAS_LOG_ONLY` | `bool` | `false` | 只显示 Muika 相关日志。调试 Muika 自身行为时有用。 |

INFO 显示系统活动，DEBUG 记录请求、工具和诊断细节。

### 平台相关

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `PROXY` | `str`（可选） | `""` | 通用出站代理地址（如 `http://127.0.0.1:7890`）。 |

Core 的联网工具（web_search、fetch_web_content、RSS、Wikipedia）与 Bot 多媒体文件下载会经过该代理。LLM 供应商 SDK 继续遵循标准 `HTTP_PROXY`/`HTTPS_PROXY` 环境变量。

## .env 示例

```ini
# 必填
MASTER_ID=123456789

# 行动模型配置名；主人格默认模型在 models.yml 中用 default: true 设置
AGENT_MODEL=deepseek

# 文件系统白名单
FS_ALLOWED_PATHS=["D:/Documents", "D:/Pictures"]

# 行动权限与代码审查
ACTION_PERMISSION=write
CODE_REVIEW_MODE=auto

# 技能系统
LOAD_USER_SKILLS=true

# 联网搜索（留空则 web_search 工具禁用）
WEB_SEARCH_PROVIDER=tavily
WEB_SEARCH_API_KEY=tvly-xxxx

# 出站代理（联网工具与多媒体下载走此代理，LLM 流量不受影响）
# PROXY=http://127.0.0.1:7890

# 日志
LOG_LEVEL=DEBUG
```

## 多设备连接

这些配置留空或使用默认值时，MAS 继续单机运行。部署步骤见[多设备部署](/guide/multi-device)。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `GATEWAY_URL` | 空 | Core 连接常驻入口的 `/cores` 地址 |
| `CORE_NODE_NAME` | `pc` | 设备名称；同一入口中不能重复 |
| `CORE_PRIORITY` | `0` | 接管优先级；数值越大越优先 |
| `LOCAL_FALLBACK` | `false` | 入口失联后继续本地活动；仅在日常电脑开启 |
| `CORE_FALLBACK_URLS` | `[]` | Bot 的备用 `/ws` 地址；主入口恢复后返回 |

Core 与 Bot 继续使用已有的 `IPC_SECRET` 认证。`CORE_WS_URL` 是 Bot 地址，不能填 Core 的 `/cores` 地址。

## 升级说明

- 旧权限开关 `ENABLE_FILE_WRITE`、`ENABLE_CODE_EXECUTION` 等不再用于选择行动范围。升级时若仍有旧开关且未设置 `ACTION_PERMISSION`，MAS 会以只读运行并提示选择。
- `AGENT_MODEL` 的旧键 `BUTLER_MODEL`、`PROXY` 的旧键 `TELEGRAM_PROXY` 仍可读取。
- `REFLECTION_COOLDOWN_HOURS`、`MAX_MEMORY_RECORDS`、`AGENT_TOOL_CONTEXT_CHARS` 已停用；上下文改由每个模型的 `context_window` 管理。
