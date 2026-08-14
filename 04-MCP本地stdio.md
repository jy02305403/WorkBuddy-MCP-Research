# MCP 本地 stdio

[← 返回总览](总览.md)

通过本机 `npx` 拉起 stdio MCP。只需本机 Node 即可加载；部分还要填 Key，或先走设备码（外部验证）。

| 连接器 ID | 名称 | 启动命令 | 运行时要求 | 认证方式 | 描述 |
|---|---|---|---|---|---|
| [edgeone-pages](#edgeone-pages) | EdgeOne Makers | `npx edgeone-pages-mcp-fullstack@latest --region china` | Node >= 20 | -- | 只需本机 Node |
| [mastergo-vibe-mcp](#mastergo-vibe-mcp) | MasterGo 莫高设计 | `npx -y @mastergo/vibe-mcp --url=http://localhost:50678` | Node >= 18 | -- | 只需本机 Node |
| [gmail](#gmail) | Gmail | `npx -y mcp-email` |  | 邮箱账号 + 授权码 | Key + Node |
| [jira](#jira) | Jira | `npx atlassian-jira-mcp-server` |  | API Token | Key + Node |
| [infimind-ecommerce-image](#infimind-ecommerce-image) | 极睿电商生图 | `npx -y @infimind/image-mcp-cli@1.0.9` | Node >= 18.0.0 | Token | Key + Node |
| [infimind-video](#infimind-video) | 极睿视频 | `npx -y @infimind/video-mcp-cli@1.0.11` | Node >= 18.0.0 | Token | Key + Node |
| [weisheng-scrm](#weisheng-scrm) | 微盛企微管家SCRM | `npx -y mcp-server-weisheng-scrm@latest` | Node >= 18 | API Key | Key + Node |
| [cloudbase](#cloudbase) | 腾讯云 CloudBase | `npx -y @cloudbase/cloudbase-mcp@latest` | Node >= 20 | CLI 登录 | 设备码（外部验证） |
| [ai-hive](#ai-hive) | AI-HIVE | `npx -y @infimind-next/ai-hive-mcp@0.2.1` | Node >= 20.19.0 | CLI 登录 | 设备码（外部验证） |

**各连接器明细**

<a id="edgeone-pages"></a>

### `edgeone-pages` — EdgeOne Makers

- **判定：** 有条件可配
- **原因：**
  - 本地 stdio（command/npx），本机需要 Node
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, runtime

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
