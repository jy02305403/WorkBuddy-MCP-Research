# 无法作为 MCP

[← 返回总览](总览.md)

认证依赖 WorkBuddy 注入（`oneid-token` / 双连接器 Token 规则），不能按 MCP 在 Cursor 里编排。仍有 `mcp.json`，不是纯 Token 连接器。章内 Cursor 片段仅供对照，不要直接使用。

## 已验证示例

### `tencent-docs`（采用）

连接方式：无法作为 MCP。明细见 [`tencent-docs`](#tencent-docs)。

- 本章无法作为 MCP 负例。WorkBuddy 走 `tencent-docs-dual-token`，必须同时连 `tencent-docs-oa` 并注入 OneID。Cursor 做不到这条注入，扫描片段不要直接用。
- 等效路径已补：开放平台个人 MCP Token 可写成 Header Key（旁路，不改判）。磁盘无 Skill；无 CLI；无 Cursor Plugin。不要和金山文档 `kdocs` 混用。

虽有 `mcp.json`（`https://docs.qq.com/openapi/mcp`），官方 `auth_injection_rules` 的 `tencent-docs-dual-token` 要求同时连接 `tencent-docs-oa`（`oneid-token`）。规则在请求时注入两路头：`Authorization: Bearer`（tencent-docs 的 mcp-oauth）和 `X-Oneid-Access-Token`（tencent-docs-oa 的 oneid-token）。适用面含 iOA / plan:ultimate / plan:exclusive。未写入项目 MCP；章内 Cursor 片段仅供对照。

| 检查 | 结果 |
|---|---|
| 磁盘 `mcp.json` | 有 URL `https://docs.qq.com/openapi/mcp`，但认证依赖双连接器注入 |
| WorkBuddy 规则 | `tencent-docs-dual-token`：同时要 tencent-docs 的 mcp-oauth 与 tencent-docs-oa 的 oneid-token |
| Cursor MCP | 做不到这条注入，未写入项目 MCP；扫描片段不要直接用 |
| 旁路个人 Token | 开放平台个人 Token 页可写成 Header Key（形态接近只需填 Key），本轮未用该 Token 做加载验证 |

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
- **等效路径：**
  - WorkBuddy 原路径：官方规则 `tencent-docs-dual-token` 在请求时注入 `Authorization: Bearer`（来自 tencent-docs 的 mcp-oauth）和 `X-Oneid-Access-Token`（来自 tencent-docs-oa 的 oneid-token）。Cursor 没有这套注入，故本连接器仍判无法作为 MCP。
  - 旁路（不改判）：腾讯文档开放平台个人 Token 页 `https://docs.qq.com/open/auth/mcp.html`，Cursor 可写成 `url` + `Authorization` Header（只需填 Key 形态）。本轮未用该 Token 做加载验证。
  - 磁盘无 Skill、无 CLI。没有 Cursor Dashboard Plugin。不要把本仓库已接通的金山文档 `kdocs` 当成腾讯文档。
- **验证记录：**
  - 本章无法作为 MCP 负例。WorkBuddy 走 `tencent-docs-dual-token`，必须同时连 `tencent-docs-oa` 并注入 OneID。Cursor 做不到这条注入，扫描片段不要直接用。
  - 等效路径已补：开放平台个人 MCP Token 可写成 Header Key（旁路，不改判）。磁盘无 Skill；无 CLI；无 Cursor Plugin。不要和金山文档 `kdocs` 混用。

| 检查 | 结果 |
|---|---|
| 磁盘 `mcp.json` | 有 URL `https://docs.qq.com/openapi/mcp`，但认证依赖双连接器注入 |
| WorkBuddy 规则 | `tencent-docs-dual-token`：同时要 tencent-docs 的 mcp-oauth 与 tencent-docs-oa 的 oneid-token |
| Cursor MCP | 做不到这条注入，未写入项目 MCP；扫描片段不要直接用 |
| 旁路个人 Token | 开放平台个人 Token 页可写成 Header Key（形态接近只需填 Key），本轮未用该 Token 做加载验证 |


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
