# MCP 本地 stdio

[← 返回总览](总览.md)

通过本机 `npx` 拉起 stdio MCP。只需本机 Node 即可加载；部分还要填 Key，或先做 CLI 预登录（外部验证）。CloudBase 走设备码，AI-HIVE 走 CLI 浏览器 OAuth。

## 已验证示例

### `edgeone-pages`（采用）

连接方式：MCP 本地 stdio · 只需本机 Node。明细见 [`edgeone-pages`](#edgeone-pages)。

- 本章 stdio · 只需本机 Node 示例。配置只有 `npx` + `--region china`，不填 Key。
- 本机已登录 EdgeOne / 腾讯云；stdio `initialize` 返回 `edgeone-pages-deploy-mcp-server` 0.0.40。
- Cursor `ready`，2 个业务工具：`account_info`、`deploy_folder`（另有 `mcp_auth`）；只读 `account_info` 成功，返回账户名与腾讯云 Account ID / APPID。不要调用 `deploy_folder`。

配置只有 `npx` 与 `--region china`，不填 Key，也不走 CLI `auth` 子命令。本机当时已登录 EdgeOne / 腾讯云（stdio 启动日志 `Already logged in`）。Cursor 侧第一次 `account_info` 曾超时、随后连接关闭，重试后成功。

| 检查 | 结果 |
|---|---|
| stdio `initialize` | `serverInfo.name=edgeone-pages-deploy-mcp-server`，`version=0.0.40` |
| `tools/list` | 2 个业务工具：`account_info`、`deploy_folder` |
| Cursor | `project-0-workbuddy-mcp-audit-edgeone-pages` 状态 `ready` |
| 只读调用 | `account_info` 成功，返回账户名与腾讯云 Account ID / APPID |

不要用 `deploy_folder` 当示例调用，那会部署站点。

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "edgeone-pages": {
      "command": "npx",
      "args": [
        "edgeone-pages-mcp-fullstack@latest",
        "--region",
        "china"
      ]
    }
  }
}
```

### `weisheng-scrm`（采用）

连接方式：MCP 本地 stdio · Key + Node。明细见 [`weisheng-scrm`](#weisheng-scrm)。

- 本章 stdio · Key + Node 示例。原定 gmail / jira / 极睿均未采用。
- 验证时写成 `SCRM_APP_KEY=${env:SCRM_APP_KEY}`，不把 Key 写进文件。扫描产物原文该字段为空。
- Cursor `ready`，6 个业务工具：`check-identity`、`fetch-url`、`list-apis`、`fetch-api-doc`、`call-api`、`upload-image`（另有 `mcp_auth`）；只读 `check-identity` 成功（APP KEY 有效，角色为超级管理员）。不要调用 `call-api` 写操作或 `upload-image`。

`npx -y mcp-server-weisheng-scrm@latest`，Key 走环境变量，不写进文件。扫描产物原文 `SCRM_APP_KEY` 为空。业务 API 还要求先读远程目录再 `list-apis`，本轮只做到身份检查。Cursor 实际加载时项目配置一度写成隔离目录里的 `node .../mcp-server-weisheng-scrm/dist/index.js`（与扫描片段的 `npx` 等价），验完已撤。

| 检查 | 结果 |
|---|---|
| Cursor | `project-0-workbuddy-mcp-audit-weisheng-scrm` 状态 `ready` |
| `tools/list` | 6 个业务工具：`check-identity`、`fetch-url`、`list-apis`、`fetch-api-doc`、`call-api`、`upload-image` |
| 只读调用 | `check-identity` 成功，APP KEY 有效，角色为超级管理员 |

不要用 `call-api` 写操作或 `upload-image` 当示例调用。

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "weisheng-scrm": {
      "command": "npx",
      "args": [
        "--registry=https://registry.npmmirror.com",
        "-y",
        "mcp-server-weisheng-scrm@latest"
      ],
      "env": {
        "SCRM_APP_KEY": "${env:SCRM_APP_KEY}",
        "SCRM_BASE_URL": "https://open.wshoto.com"
      }
    }
  }
}
```

### 原定 `gmail`（未采用）

- gmail 无应用专用密码；jira 不创建 Atlassian 站点；极睿生图/视频无专业版账号。
- mcp-email 需要 Gmail 应用专用密码。本账号打开应用专用密码页提示「您的账号不支持您正在尝试的设置」。
- 两步验证/应用专用密码不可用时，不能当 stdio · Key + Node 的 Cursor 示例。
- 该连接器仍列在本章表中，明细见 [`gmail`](#gmail)。

### 原定 `jira`（未采用）

- 需要 Jira Cloud 站点名、登录邮箱和 API Token。用户要求改换，不为此验证创建 Atlassian 站点。
- 该连接器仍列在本章表中，明细见 [`jira`](#jira)。

### 原定 `infimind-ecommerce-image`（未采用）

- 需要极睿专业版/企业版个人账户的 MCP Token。用户没有该账号。
- 该连接器仍列在本章表中，明细见 [`infimind-ecommerce-image`](#infimind-ecommerce-image)。

### 原定 `infimind-video`（未采用）

- 同厂商极睿视频 Token。用户没有极睿账号，与电商生图一并跳过。
- 该连接器仍列在本章表中，明细见 [`infimind-video`](#infimind-video)。

### `ai-hive`（采用）

连接方式：MCP 本地 stdio · CLI 预登录。明细见 [`ai-hive`](#ai-hive)。

- 本章 CLI 预登录示例。实际是终端 `npx ... auth` 后的浏览器 OAuth（本机回调），没有设备码。
- 先跑 `npx -y @infimind-next/ai-hive-mcp@0.2.1 auth`，`status` 为 `Authenticated`，再写入 Cursor stdio。
- stdio / Cursor 均 `ready`，列出 7 个工具；只读调用 `get_user_info` 成功（返回账户摘要，钱包余额为 0）。

WorkBuddy 把 `cloudbase` 和 `ai-hive` 都标成 `preAuth: cli`。实证：CloudBase 是 MCP `authMode=device`（页面输入 `user_code`）；AI-HIVE 是终端 `npx ... auth` 后的浏览器 OAuth + 本机回调，没有设备码。先跑 `npx -y @infimind-next/ai-hive-mcp@0.2.1 auth`，`status` 为 `Authenticated`，再写入 Cursor stdio。包装要求 Node `>=20.19.0`，本机当时是 `v20.14.0`，npm 有 `EBADENGINE` 警告，stdio 仍能握手。

| 检查 | 结果 |
|---|---|
| stdio `initialize` | `serverInfo.name=ai-hive`，`version=0.2.1` |
| `tools/list` | 7 个：`get_user_info`、`list_models`、`upload_media_from_path`、`chat_text`、`generate_image`、`generate_video`、`get_generation_task` |
| 只读调用 | `get_user_info` 成功，返回账户摘要（含脱敏手机号与钱包余额，余额为 0） |
| Cursor | Reload 后服务器 `ready`，同一只读调用成功 |

只读调用不要用 `chat_text` / `generate_image` / `generate_video`，那些会计费。

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "ai-hive": {
      "command": "npx",
      "args": [
        "-y",
        "@infimind-next/ai-hive-mcp@0.2.1"
      ]
    }
  }
}
```

### 原定 `cloudbase`（未采用）

- CloudBase 设备码授权页要求先创建环境，本账号创建向导没有免费体验版，按约定换 ID。AI-HIVE 实际是 CLI 浏览器 OAuth，不是设备码。
- MCP 能加载并列出工具；未登录时 `queryEnv` 返回 `AUTH_REQUIRED`。
- `authMode=device` 会发 `user_code`，这才是设备码。授权页要求先创建环境，本账号创建向导没有免费体验版。
- 该连接器仍列在本章表中，明细见 [`cloudbase`](#cloudbase)。

| 连接器 ID | 名称 | 启动命令 | 运行时要求 | 认证方式 | 描述 |
|---|---|---|---|---|---|
| [edgeone-pages](#edgeone-pages) | EdgeOne Makers | `npx edgeone-pages-mcp-fullstack@latest --region china` | Node >= 20 | -- | 只需本机 Node |
| [mastergo-vibe-mcp](#mastergo-vibe-mcp) | MasterGo 莫高设计 | `npx -y @mastergo/vibe-mcp --url=http://localhost:50678` | Node >= 18 | -- | 只需本机 Node |
| [gmail](#gmail) | Gmail | `npx -y mcp-email` |  | 邮箱账号 + 授权码 | Key + Node |
| [jira](#jira) | Jira | `npx atlassian-jira-mcp-server` |  | API Token | Key + Node |
| [infimind-ecommerce-image](#infimind-ecommerce-image) | 极睿电商生图 | `npx -y @infimind/image-mcp-cli@1.0.9` | Node >= 18.0.0 | Token | Key + Node |
| [infimind-video](#infimind-video) | 极睿视频 | `npx -y @infimind/video-mcp-cli@1.0.11` | Node >= 18.0.0 | Token | Key + Node |
| [weisheng-scrm](#weisheng-scrm) | 微盛企微管家SCRM | `npx -y mcp-server-weisheng-scrm@latest` | Node >= 18 | API Key | Key + Node |
| [cloudbase](#cloudbase) | 腾讯云 CloudBase | `npx -y @cloudbase/cloudbase-mcp@latest` | Node >= 20 | 设备码 | CLI 预登录（外部验证） |
| [ai-hive](#ai-hive) | AI-HIVE | `npx -y @infimind-next/ai-hive-mcp@0.2.1` | Node >= 20.19.0 | 浏览器 OAuth | CLI 预登录（外部验证） |

**各连接器明细**

<a id="edgeone-pages"></a>

### `edgeone-pages` — EdgeOne Makers

- **判定：** 有条件可配
- **原因：**
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime
- **验证记录：**
  - 本章 stdio · 只需本机 Node 示例。配置只有 `npx` + `--region china`，不填 Key。
  - 本机已登录 EdgeOne / 腾讯云；stdio `initialize` 返回 `edgeone-pages-deploy-mcp-server` 0.0.40。
  - Cursor `ready`，2 个业务工具：`account_info`、`deploy_folder`（另有 `mcp_auth`）；只读 `account_info` 成功，返回账户名与腾讯云 Account ID / APPID。不要调用 `deploy_folder`。

| 检查 | 结果 |
|---|---|
| stdio `initialize` | `serverInfo.name=edgeone-pages-deploy-mcp-server`，`version=0.0.40` |
| `tools/list` | 2 个业务工具：`account_info`、`deploy_folder` |
| Cursor | `project-0-workbuddy-mcp-audit-edgeone-pages` 状态 `ready` |
| 只读调用 | `account_info` 成功，返回账户名与腾讯云 Account ID / APPID |

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "edgeone-pages": {
      "command": "npx",
      "args": [
        "edgeone-pages-mcp-fullstack@latest",
        "--region",
        "china"
      ]
    }
  }
}
```


**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "edgeone-pages": {
      "timeout": 600,
      "command": "npx",
      "args": [
        "edgeone-pages-mcp-fullstack@latest",
        "--region",
        "china"
      ],
      "runtime": {
        "type": "node",
        "version": ">=20"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "edgeone-pages": {
      "command": "npx",
      "args": [
        "edgeone-pages-mcp-fullstack@latest",
        "--region",
        "china"
      ]
    }
  }
}
```

<a id="mastergo-vibe-mcp"></a>

### `mastergo-vibe-mcp` — MasterGo 莫高设计

- **判定：** 有条件可配
- **原因：**
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 原文 npmRegistry=https://registry.npmmirror.com，Cursor 片段未保留该字段
  - 未映射到 Cursor 片段的字段: runtime, type

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "mastergo": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@mastergo/vibe-mcp",
        "--url=http://localhost:50678"
      ],
      "env": {
        "NO_PROXY": "localhost,127.0.0.1,::1"
      },
      "runtime": {
        "type": "node",
        "version": ">=18"
      },
      "npmRegistry": "https://registry.npmmirror.com"
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "mastergo": {
      "command": "npx",
      "args": [
        "-y",
        "@mastergo/vibe-mcp",
        "--url=http://localhost:50678"
      ],
      "env": {
        "NO_PROXY": "localhost,127.0.0.1,::1"
      }
    }
  }
}
```

<a id="gmail"></a>

### `gmail` — Gmail

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${EMAIL_PASSWORD}, ${EMAIL_USER}
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: type
  - 磁盘有 mcp.json，但不在官方 connectors.json 索引中
- **需填写：** `${EMAIL_PASSWORD}`, `${EMAIL_USER}`
- **补充：**
  - mcp-email 需要 Gmail 应用专用密码。本账号打开应用专用密码页提示「您的账号不支持您正在尝试的设置」。
  - 两步验证/应用专用密码不可用时，不能当 stdio · Key + Node 的 Cursor 示例。

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "gmail": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "mcp-email"
      ],
      "env": {
        "EMAIL_USER": "${EMAIL_USER}",
        "EMAIL_PASSWORD": "${EMAIL_PASSWORD}",
        "EMAIL_TYPE": "gmail"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "gmail": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-email"
      ],
      "env": {
        "EMAIL_USER": "${EMAIL_USER}",
        "EMAIL_PASSWORD": "${EMAIL_PASSWORD}",
        "EMAIL_TYPE": "gmail"
      }
    }
  }
}
```

<a id="jira"></a>

### `jira` — Jira

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${JIRA_API_TOKEN}, ${JIRA_BASE_URL}, ${JIRA_USERNAME}
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: type
  - 磁盘有 mcp.json，但不在官方 connectors.json 索引中
- **需填写：** `${JIRA_API_TOKEN}`, `${JIRA_BASE_URL}`, `${JIRA_USERNAME}`
- **补充：**
  - 需要 Jira Cloud 站点名、登录邮箱和 API Token。用户要求改换，不为此验证创建 Atlassian 站点。

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "jira": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "atlassian-jira-mcp-server"
      ],
      "env": {
        "ATLASSIAN_SITE_NAME": "${JIRA_BASE_URL}",
        "ATLASSIAN_USER_EMAIL": "${JIRA_USERNAME}",
        "ATLASSIAN_API_TOKEN": "${JIRA_API_TOKEN}"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": [
        "atlassian-jira-mcp-server"
      ],
      "env": {
        "ATLASSIAN_SITE_NAME": "${JIRA_BASE_URL}",
        "ATLASSIAN_USER_EMAIL": "${JIRA_USERNAME}",
        "ATLASSIAN_API_TOKEN": "${JIRA_API_TOKEN}"
      }
    }
  }
}
```

<a id="infimind-ecommerce-image"></a>

### `infimind-ecommerce-image` — 极睿电商生图

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${MCP_TOKEN}
  - 同目录有 token-schema.json，需要用户填写 Key
  - 本地 stdio（command/npx），本机需要 Node
  - 含 staticEnv
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime, disabledTools, type
- **需填写：** `${MCP_TOKEN}`
- **补充：**
  - 需要极睿专业版/企业版个人账户的 MCP Token。用户没有该账号。

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "infimind-ecommerce-image": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@infimind/image-mcp-cli@1.0.9"
      ],
      "runtime": {
        "type": "node",
        "version": ">=18.0.0"
      },
      "env": {
        "MCP_TOKEN": "${MCP_TOKEN}"
      },
      "staticEnv": {
        "API_URL": "https://aigc-next.ecpro.com"
      },
      "timeout": 600000,
      "disabledTools": [
        "get_user_credits",
        "get_user_products",
        "create_smart_refine_task",
        "prepare_koc_collage_task",
        "submit_koc_collage_task",
        "create_image_expand_task",
        "prepare_image_expand_task",
        "submit_image_expand_task",
        "create_color_change_task",
        "create_visual_migration_task",
        "create_koc_note_package_task",
        "prepare_koc_note_package_task",
        "submit_koc_note_package_task"
      ]
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "infimind-ecommerce-image": {
      "command": "npx",
      "args": [
        "-y",
        "@infimind/image-mcp-cli@1.0.9"
      ],
      "env": {
        "MCP_TOKEN": "${MCP_TOKEN}",
        "API_URL": "https://aigc-next.ecpro.com"
      }
    }
  }
}
```

<a id="infimind-video"></a>

### `infimind-video` — 极睿视频

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${SORA_MCP_TOKEN}
  - 同目录有 token-schema.json，需要用户填写 Key
  - 本地 stdio（command/npx），本机需要 Node
  - 含 staticEnv
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime, type
- **需填写：** `${SORA_MCP_TOKEN}`
- **补充：**
  - 同厂商极睿视频 Token。用户没有极睿账号，与电商生图一并跳过。

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "infimind-video": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@infimind/video-mcp-cli@1.0.11"
      ],
      "env": {
        "SORA_MCP_TOKEN": "${SORA_MCP_TOKEN}"
      },
      "staticEnv": {
        "SORA_API_URL": "https://aigc-next.iclip.cn/api"
      },
      "timeout": 60000,
      "runtime": {
        "type": "node",
        "version": ">=18.0.0"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "infimind-video": {
      "command": "npx",
      "args": [
        "-y",
        "@infimind/video-mcp-cli@1.0.11"
      ],
      "env": {
        "SORA_MCP_TOKEN": "${SORA_MCP_TOKEN}",
        "SORA_API_URL": "https://aigc-next.iclip.cn/api"
      }
    }
  }
}
```

<a id="weisheng-scrm"></a>

### `weisheng-scrm` — 微盛企微管家SCRM

- **判定：** 有条件可配
- **原因：**
  - 同目录有 token-schema.json，需要用户填写 Key
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime, disabled, type
- **验证记录：**
  - 本章 stdio · Key + Node 示例。原定 gmail / jira / 极睿均未采用。
  - 验证时写成 `SCRM_APP_KEY=${env:SCRM_APP_KEY}`，不把 Key 写进文件。扫描产物原文该字段为空。
  - Cursor `ready`，6 个业务工具：`check-identity`、`fetch-url`、`list-apis`、`fetch-api-doc`、`call-api`、`upload-image`（另有 `mcp_auth`）；只读 `check-identity` 成功（APP KEY 有效，角色为超级管理员）。不要调用 `call-api` 写操作或 `upload-image`。
  - 原定 `gmail`，已更换。gmail 无应用专用密码；jira 不创建 Atlassian 站点；极睿生图/视频无专业版账号。

| 检查 | 结果 |
|---|---|
| Cursor | `project-0-workbuddy-mcp-audit-weisheng-scrm` 状态 `ready` |
| `tools/list` | 6 个业务工具：`check-identity`、`fetch-url`、`list-apis`、`fetch-api-doc`、`call-api`、`upload-image` |
| 只读调用 | `check-identity` 成功，APP KEY 有效，角色为超级管理员 |

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "weisheng-scrm": {
      "command": "npx",
      "args": [
        "--registry=https://registry.npmmirror.com",
        "-y",
        "mcp-server-weisheng-scrm@latest"
      ],
      "env": {
        "SCRM_APP_KEY": "${env:SCRM_APP_KEY}",
        "SCRM_BASE_URL": "https://open.wshoto.com"
      }
    }
  }
}
```


**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "weisheng-scrm": {
      "type": "stdio",
      "timeout": 120000,
      "command": "npx",
      "args": [
        "--registry=https://registry.npmmirror.com",
        "-y",
        "mcp-server-weisheng-scrm@latest"
      ],
      "runtime": {
        "type": "node",
        "version": ">=18"
      },
      "env": {
        "SCRM_APP_KEY": "",
        "SCRM_BASE_URL": "https://open.wshoto.com",
        "npm_config_registry": "https://registry.npmmirror.com"
      },
      "disabled": false
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "weisheng-scrm": {
      "command": "npx",
      "args": [
        "--registry=https://registry.npmmirror.com",
        "-y",
        "mcp-server-weisheng-scrm@latest"
      ],
      "env": {
        "SCRM_APP_KEY": "",
        "SCRM_BASE_URL": "https://open.wshoto.com",
        "npm_config_registry": "https://registry.npmmirror.com"
      }
    }
  }
}
```

<a id="cloudbase"></a>

### `cloudbase` — 腾讯云 CloudBase

- **判定：** 有条件可配
- **原因：**
  - 本地 stdio（command/npx），本机需要 Node
  - 含 staticEnv
  - preAuth 为 cli，需先走 WorkBuddy/CLI 登录
- **翻译备注：**
  - 已从 Cursor 片段移除 staticEnv: INTEGRATION_IDE
  - 未映射到 Cursor 片段的字段: runtime
- **补充：**
  - MCP 能加载并列出工具；未登录时 `queryEnv` 返回 `AUTH_REQUIRED`。
  - `authMode=device` 会发 `user_code`，这才是设备码。授权页要求先创建环境，本账号创建向导没有免费体验版。

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "cloudbase": {
      "command": "npx",
      "args": [
        "-y",
        "@cloudbase/cloudbase-mcp@latest"
      ],
      "runtime": {
        "type": "node",
        "version": ">=20"
      },
      "staticEnv": {
        "INTEGRATION_IDE": "WorkBuddy"
      }
    }
  },
  "preAuth": "cli"
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "cloudbase": {
      "command": "npx",
      "args": [
        "-y",
        "@cloudbase/cloudbase-mcp@latest"
      ]
    }
  }
}
```

<a id="ai-hive"></a>

### `ai-hive` — AI-HIVE

- **判定：** 有条件可配
- **原因：**
  - 本地 stdio（command/npx），本机需要 Node
  - preAuth 为 cli，需先走 WorkBuddy/CLI 登录
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime, type
- **验证记录：**
  - 本章 CLI 预登录示例。实际是终端 `npx ... auth` 后的浏览器 OAuth（本机回调），没有设备码。
  - 先跑 `npx -y @infimind-next/ai-hive-mcp@0.2.1 auth`，`status` 为 `Authenticated`，再写入 Cursor stdio。
  - stdio / Cursor 均 `ready`，列出 7 个工具；只读调用 `get_user_info` 成功（返回账户摘要，钱包余额为 0）。
  - 原定 `cloudbase`，已更换。CloudBase 设备码授权页要求先创建环境，本账号创建向导没有免费体验版，按约定换 ID。AI-HIVE 实际是 CLI 浏览器 OAuth，不是设备码。

| 检查 | 结果 |
|---|---|
| stdio `initialize` | `serverInfo.name=ai-hive`，`version=0.2.1` |
| `tools/list` | 7 个：`get_user_info`、`list_models`、`upload_media_from_path`、`chat_text`、`generate_image`、`generate_video`、`get_generation_task` |
| 只读调用 | `get_user_info` 成功，返回账户摘要（含脱敏手机号与钱包余额，余额为 0） |
| Cursor | Reload 后服务器 `ready`，同一只读调用成功 |

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "ai-hive": {
      "command": "npx",
      "args": [
        "-y",
        "@infimind-next/ai-hive-mcp@0.2.1"
      ]
    }
  }
}
```


**WorkBuddy 原文**

```json
{
  "preAuth": "cli",
  "mcpServers": {
    "ai-hive": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@infimind-next/ai-hive-mcp@0.2.1"
      ],
      "timeout": 60000,
      "runtime": {
        "type": "node",
        "version": ">=20.19.0"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "ai-hive": {
      "command": "npx",
      "args": [
        "-y",
        "@infimind-next/ai-hive-mcp@0.2.1"
      ]
    }
  }
}
```
