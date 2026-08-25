# 只需填 Key

[← 返回总览](总览.md)

有 MCP URL，原文认证方式为 Token / API Key / Bearer 等。Cursor 能加载该 MCP，调用前要维护密钥。不是纯 Token 连接器。

## 已验证示例

### `github-remote`（采用）

连接方式：只需填 Key。明细见 [`github-remote`](#github-remote)。

- 本章只需填 Key 示例。与 `github` 同一 URL；OAuth/DCR 走不通，Header 里带 Bearer PAT 可以。
- 扫描产物的 Cursor 片段没有 Authorization（WorkBuddy 原文为空）。验证时写成 `Authorization: Bearer ${env:GITHUB_PAT}`。
- Cursor `ready`，44 个业务工具（另有 `mcp_auth`）；只读 `get_me` 成功，返回已认证用户的 login 与公开资料摘要。不要调用 `create_*` / `delete_file` / `push_files`。

与 `github` 同一 URL `https://api.githubcopilot.com/mcp/`，不能同时配。PAT 放在 Windows 用户环境变量 `GITHUB_PAT`，改完后要完全重启 Cursor。

| 检查 | 结果 |
|---|---|
| Cursor | `project-0-workbuddy-mcp-audit-github-remote` 状态 `ready` |
| `tools/list` | 44 个业务工具（另有 `mcp_auth`），含 `get_me`、`search_repositories`、`list_issues` 等 |
| 只读调用 | `get_me` 成功，返回已认证用户的 login 与公开资料摘要 |

不要用 `create_*` / `delete_file` / `push_files` / `merge_pull_request` 当示例调用。

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "github-remote": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:GITHUB_PAT}"
      }
    }
  }
}
```

| 连接器 ID | 名称 | 地址 | 认证方式 | 描述 |
|---|---|---|---|---|
| [bugly-token](#bugly-token) | Bugly 质量概览 | `https://bugly.tds.qq.com/mcp` | Bearer Token | 只需填 Key |
| [cisp-mcp](#cisp-mcp) | 水滴征信 | `https://cisp.zenitera.com/mcp` | Bearer Token | 只需填 Key |
| [gangtise-mcp](#gangtise-mcp) | Gangtise投研 | `https://openapi.gangtise.com/application/open-mcp/` | accessKey + secretKey | 只需填 Key |
| [gildata](#gildata) | 恒生聚源 MCP | `https://api.gildata.com/mcp-servers/aidata-assistant-srv-tool?token=${GILDATA_TOKEN}` | Token (URL 参数) | 只需填 Key |
| [github-remote](#github-remote) | GitHub (remote) | `https://api.githubcopilot.com/mcp/` | Bearer Token | 只需填 Key |
| [kuaicha-search](#kuaicha-search) | 同花顺快查企业数据 | `https://bizveris.kuaicha365.com/mcp?source=workbuddy` | Bearer Token | 只需填 Key |
| [linkfox-product-selection](#linkfox-product-selection) | Linkfox 选品 | `https://mcp-tool-gateway.linkfox.com/mcp/any-tool` | Bearer Token | 只需填 Key |
| [opendata](#opendata) | 及刻智能·时空数据 | `https://mcp.isjike.com/mcp-servers/opendata/sse` | Bearer Token | 只需填 Key |
| [patsnap-search](#patsnap-search) | 智慧芽专利&文献融合检索 | `https://connect.zhihuiya.com/2b0355/logic-mcp?apikey=${PATSNAP_API_KEY}` | API Key (URL 参数) | 只需填 Key |
| [picset-commerce-images](#picset-commerce-images) | Picset AI 电商图片 | `https://picsetai.cn/functions/v1/agent-mcp-v1/mcp` | Bearer Token | 只需填 Key |
| [picset-video-generation](#picset-video-generation) | Picset AI 视频生成 | `https://picsetai.cn/functions/v1/agent-video-mcp-v1/mcp` | Bearer Token | 只需填 Key |
| [tencent-map](#tencent-map) | 腾讯地图 | `https://mcp.map.qq.com/sse?key=${TENCENT_MAP_KEY}&format=0` | API Key (URL 参数) | 只需填 Key |
| [wind-finance](#wind-finance) | Wind 金融数据 | `https://mcp.wind.com.cn/vserver_workbuddy/mcp/` | Bearer Token | 只需填 Key |
| [yingmi-mcp](#yingmi-mcp) | 盈米MCP | `https://stargate.yingmi.com/mcp/v2?apiKey=${YINGMI_API_KEY}` | API Key (URL 参数) | 只需填 Key |
| [youshu-bd-mate](#youshu-bd-mate) | 有数智客 · 对公(To B)营销助手 | `https://open.yscredit.com/ys-mcp/report` | Bearer Token | 只需填 Key |
| [zfs-fssc-ai](#zfs-fssc-ai) | 中兴新云AI智报 | `https://mcpdemo.ztccloud.com.cn/sse` | Header Key + Password | 只需填 Key |

**各连接器明细**

<a id="bugly-token"></a>

### `bugly-token` — Bugly 质量概览

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${BUGLY_ACCESS_TOKEN}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${BUGLY_ACCESS_TOKEN}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "bugly": {
      "type": "streamableHttp",
      "url": "https://bugly.tds.qq.com/mcp",
      "headers": {
        "Authorization": "Bearer ${BUGLY_ACCESS_TOKEN}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "bugly": {
      "url": "https://bugly.tds.qq.com/mcp",
      "headers": {
        "Authorization": "Bearer ${BUGLY_ACCESS_TOKEN}"
      }
    }
  }
}
```

<a id="cisp-mcp"></a>

### `cisp-mcp` — 水滴征信

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${CISP_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${CISP_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "cisp-mcp": {
      "type": "streamableHttp",
      "url": "https://cisp.zenitera.com/mcp",
      "headers": {
        "Authorization": "Bearer ${CISP_API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "cisp-mcp": {
      "url": "https://cisp.zenitera.com/mcp",
      "headers": {
        "Authorization": "Bearer ${CISP_API_KEY}"
      }
    }
  }
}
```

<a id="gangtise-mcp"></a>

### `gangtise-mcp` — Gangtise投研

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${GTS_ACCESS_KEY}, ${GTS_SECRET_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${GTS_ACCESS_KEY}`, `${GTS_SECRET_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "gangtise-mcp": {
      "type": "streamableHttp",
      "url": "https://openapi.gangtise.com/application/open-mcp/",
      "headers": {
        "accessKey": "${GTS_ACCESS_KEY}",
        "secretKey": "${GTS_SECRET_KEY}"
      },
      "timeout": 60000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "gangtise-mcp": {
      "url": "https://openapi.gangtise.com/application/open-mcp/",
      "headers": {
        "accessKey": "${GTS_ACCESS_KEY}",
        "secretKey": "${GTS_SECRET_KEY}"
      }
    }
  }
}
```

<a id="gildata"></a>

### `gildata` — 恒生聚源 MCP

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${GILDATA_TOKEN}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${GILDATA_TOKEN}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "gildata-finance-data": {
      "type": "streamableHttp",
      "url": "https://api.gildata.com/mcp-servers/aidata-assistant-srv-tool?token=${GILDATA_TOKEN}",
      "timeout": 180000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "gildata-finance-data": {
      "url": "https://api.gildata.com/mcp-servers/aidata-assistant-srv-tool?token=${GILDATA_TOKEN}"
    }
  }
}
```

<a id="github-remote"></a>

### `github-remote` — GitHub (remote)

- **判定：** 可直连
- **原因：**
  - 标准远程 URL，无密钥占位符，无 WorkBuddy 私有字段
- **翻译备注：**
  - 已丢弃空 headers.Authorization
  - 磁盘有 mcp.json，但不在官方 connectors.json 索引中
- **验证记录：**
  - 本章只需填 Key 示例。与 `github` 同一 URL；OAuth/DCR 走不通，Header 里带 Bearer PAT 可以。
  - 扫描产物的 Cursor 片段没有 Authorization（WorkBuddy 原文为空）。验证时写成 `Authorization: Bearer ${env:GITHUB_PAT}`。
  - Cursor `ready`，44 个业务工具（另有 `mcp_auth`）；只读 `get_me` 成功，返回已认证用户的 login 与公开资料摘要。不要调用 `create_*` / `delete_file` / `push_files`。

| 检查 | 结果 |
|---|---|
| Cursor | `project-0-workbuddy-mcp-audit-github-remote` 状态 `ready` |
| `tools/list` | 44 个业务工具（另有 `mcp_auth`），含 `get_me`、`search_repositories`、`list_issues` 等 |
| 只读调用 | `get_me` 成功，返回已认证用户的 login 与公开资料摘要 |

**Cursor 片段**（验证期间写入项目 `.cursor/mcp.json`，验完已撤）

```json
{
  "mcpServers": {
    "github-remote": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:GITHUB_PAT}"
      }
    }
  }
}
```


**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "github-remote": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": ""
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "github-remote": {
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

<a id="kuaicha-search"></a>

### `kuaicha-search` — 同花顺快查企业数据

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${KUAICHA_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${KUAICHA_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "kuaicha-search": {
      "type": "streamableHttp",
      "url": "https://bizveris.kuaicha365.com/mcp?source=workbuddy",
      "headers": {
        "open-authorization": "Bearer ${KUAICHA_API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "kuaicha-search": {
      "url": "https://bizveris.kuaicha365.com/mcp?source=workbuddy",
      "headers": {
        "open-authorization": "Bearer ${KUAICHA_API_KEY}"
      }
    }
  }
}
```

<a id="linkfox-product-selection"></a>

### `linkfox-product-selection` — Linkfox 选品

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${LINKFOX_AGENT_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: type
- **需填写：** `${LINKFOX_AGENT_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "linkfox-product-selection": {
      "type": "streamableHttp",
      "url": "https://mcp-tool-gateway.linkfox.com/mcp/any-tool",
      "headers": {
        "Authorization": "${LINKFOX_AGENT_API_KEY}"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "linkfox-product-selection": {
      "url": "https://mcp-tool-gateway.linkfox.com/mcp/any-tool",
      "headers": {
        "Authorization": "${LINKFOX_AGENT_API_KEY}"
      }
    }
  }
}
```

<a id="opendata"></a>

### `opendata` — 及刻智能·时空数据

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${REGION_INSIGHT_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${REGION_INSIGHT_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "opendata": {
      "type": "sse",
      "url": "https://mcp.isjike.com/mcp-servers/opendata/sse",
      "headers": {
        "Authorization": "Bearer ${REGION_INSIGHT_API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "opendata": {
      "url": "https://mcp.isjike.com/mcp-servers/opendata/sse",
      "headers": {
        "Authorization": "Bearer ${REGION_INSIGHT_API_KEY}"
      }
    }
  }
}
```

<a id="patsnap-search"></a>

### `patsnap-search` — 智慧芽专利&文献融合检索

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${PATSNAP_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${PATSNAP_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "patsnap-search": {
      "type": "streamableHttp",
      "url": "https://connect.zhihuiya.com/2b0355/logic-mcp?apikey=${PATSNAP_API_KEY}",
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "patsnap-search": {
      "url": "https://connect.zhihuiya.com/2b0355/logic-mcp?apikey=${PATSNAP_API_KEY}"
    }
  }
}
```

<a id="picset-commerce-images"></a>

### `picset-commerce-images` — Picset AI 电商图片

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${PICSET_AGENT_SK}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${PICSET_AGENT_SK}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "picset-commerce-images": {
      "type": "streamableHttp",
      "url": "https://picsetai.cn/functions/v1/agent-mcp-v1/mcp",
      "headers": {
        "Authorization": "Bearer ${PICSET_AGENT_SK}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "picset-commerce-images": {
      "url": "https://picsetai.cn/functions/v1/agent-mcp-v1/mcp",
      "headers": {
        "Authorization": "Bearer ${PICSET_AGENT_SK}"
      }
    }
  }
}
```

<a id="picset-video-generation"></a>

### `picset-video-generation` — Picset AI 视频生成

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${PICSET_AGENT_SK}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${PICSET_AGENT_SK}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "picset-video-generation": {
      "type": "streamableHttp",
      "url": "https://picsetai.cn/functions/v1/agent-video-mcp-v1/mcp",
      "headers": {
        "Authorization": "Bearer ${PICSET_AGENT_SK}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "picset-video-generation": {
      "url": "https://picsetai.cn/functions/v1/agent-video-mcp-v1/mcp",
      "headers": {
        "Authorization": "Bearer ${PICSET_AGENT_SK}"
      }
    }
  }
}
```

<a id="tencent-map"></a>

### `tencent-map` — 腾讯地图

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${TENCENT_MAP_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${TENCENT_MAP_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "tencent-map": {
      "type": "sse",
      "url": "https://mcp.map.qq.com/sse?key=${TENCENT_MAP_KEY}&format=0",
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "tencent-map": {
      "url": "https://mcp.map.qq.com/sse?key=${TENCENT_MAP_KEY}&format=0"
    }
  }
}
```

<a id="wind-finance"></a>

### `wind-finance` — Wind 金融数据

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${WIND_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${WIND_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "wind-finance": {
      "type": "streamableHttp",
      "url": "https://mcp.wind.com.cn/vserver_workbuddy/mcp/",
      "headers": {
        "Authorization": "Bearer ${WIND_API_KEY}",
        "Accept": "application/json, text/event-stream"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "wind-finance": {
      "url": "https://mcp.wind.com.cn/vserver_workbuddy/mcp/",
      "headers": {
        "Authorization": "Bearer ${WIND_API_KEY}",
        "Accept": "application/json, text/event-stream"
      }
    }
  }
}
```

<a id="yingmi-mcp"></a>

### `yingmi-mcp` — 盈米MCP

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${YINGMI_API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${YINGMI_API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "yingmi-mcp": {
      "type": "streamableHttp",
      "url": "https://stargate.yingmi.com/mcp/v2?apiKey=${YINGMI_API_KEY}",
      "env": {
        "YINGMI_API_KEY": "${YINGMI_API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "yingmi-mcp": {
      "url": "https://stargate.yingmi.com/mcp/v2?apiKey=${YINGMI_API_KEY}"
    }
  }
}
```

<a id="youshu-bd-mate"></a>

### `youshu-bd-mate` — 有数智客 · 对公(To B)营销助手

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${API_KEY}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${API_KEY}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "youshu-bd-mate": {
      "type": "streamableHttp",
      "url": "https://open.yscredit.com/ys-mcp/report",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "youshu-bd-mate": {
      "url": "https://open.yscredit.com/ys-mcp/report",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

<a id="zfs-fssc-ai"></a>

### `zfs-fssc-ai` — 中兴新云AI智报

- **判定：** 有条件可配
- **原因：**
  - 配置含密钥占位符: ${ZFS_LOGIN_KEY}, ${ZFS_PASSWORD}
  - 同目录有 token-schema.json，需要用户填写 Key
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout, type
- **需填写：** `${ZFS_LOGIN_KEY}`, `${ZFS_PASSWORD}`

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "zfs-fssc-ai": {
      "type": "sse",
      "url": "https://mcpdemo.ztccloud.com.cn/sse",
      "headers": {
        "X-Zfs-Login-Key": "${ZFS_LOGIN_KEY}",
        "X-Zfs-Login-Password": "${ZFS_PASSWORD}"
      },
      "timeout": 120000
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "zfs-fssc-ai": {
      "url": "https://mcpdemo.ztccloud.com.cn/sse",
      "headers": {
        "X-Zfs-Login-Key": "${ZFS_LOGIN_KEY}",
        "X-Zfs-Login-Password": "${ZFS_PASSWORD}"
      }
    }
  }
}
```
