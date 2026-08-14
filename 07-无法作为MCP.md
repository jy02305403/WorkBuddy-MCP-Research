# 无法作为 MCP

[← 返回总览](总览.md)

认证依赖 WorkBuddy 注入（`oneid-token` / 双连接器 Token 规则），不能按 MCP 在 Cursor 里编排。仍有 `mcp.json`，不是纯 Token 连接器。章内 Cursor 片段仅供对照，不要直接使用。

| 连接器 ID | 名称 | 地址 | 认证方式 | 描述 |
|---|---|---|---|---|
| [tencent-docs](#tencent-docs) | 腾讯文档 | `https://docs.qq.com/openapi/mcp` | OAuth | 无法作为 MCP；依赖 WorkBuddy 注入 |
| [tencent-docs-oa](#tencent-docs-oa) | 腾讯文档企业版 | `https://saas.docs.qq.com/api/v6/open/agent/mcp` | OneID Token | 无法作为 MCP；依赖 WorkBuddy 注入 |

**各连接器明细**

<a id="tencent-docs"></a>

### `tencent-docs` — 腾讯文档

- **判定：** 无法作为 Cursor MCP
- **原因：**
  - 官方 auth_injection_rules「tencent-docs-dual-token」要求同时连接 tencent-docs-oa
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "tencent-docs": {
      "timeout": 600,
      "url": "https://docs.qq.com/openapi/mcp"
    }
  }
}
```

**Cursor 片段**

无法作为 Cursor MCP，下面片段仅供对照，不要直接使用。

```json
{
  "mcpServers": {
    "tencent-docs": {
      "url": "https://docs.qq.com/openapi/mcp"
    }
  }
}
```

<a id="tencent-docs-oa"></a>

### `tencent-docs-oa` — 腾讯文档企业版

- **判定：** 无法作为 Cursor MCP
- **原因：**
  - 索引 auth_mode 为 oneid-token，认证依赖 WorkBuddy 注入
  - 官方 auth_injection_rules「tencent-docs-dual-token」要求同时连接 tencent-docs
- **翻译备注：**
  - 未映射到 Cursor 片段的字段: timeout

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "tencent-docs-oa": {
      "timeout": 600,
      "url": "https://saas.docs.qq.com/api/v6/open/agent/mcp"
    }
  }
}
```

**Cursor 片段**

无法作为 Cursor MCP，下面片段仅供对照，不要直接使用。

```json
{
  "mcpServers": {
    "tencent-docs-oa": {
      "url": "https://saas.docs.qq.com/api/v6/open/agent/mcp"
    }
  }
}
```
