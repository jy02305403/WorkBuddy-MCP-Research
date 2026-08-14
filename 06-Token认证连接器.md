# 纯 Token 连接器

[← 返回总览](总览.md)

没有 `mcp.json`，密钥给 Skill 用，不能当 MCP。Cursor 不读 `token-schema.json`。

| 连接器 ID | 名称 | 申请地址 | 所需凭据 | 认证方式 | 描述 |
|---|---|---|---|---|---|
| [ctrip-wendao](#ctrip-wendao) | 携程问道 | `https://www.ctrip.com/wendao/openclaw` | `WENDAO_API_KEY` | API Token | 纯 Token，不是 MCP |
| [netease-mail](#netease-mail) | 网易邮箱 | `https://help.mail.163.com/...` | `NETEASE_EMAIL_USER` + `NETEASE_EMAIL_PASS` | IMAP/SMTP 授权码 | 纯 Token，不是 MCP |

**各连接器明细**

<a id="ctrip-wendao"></a>

### `ctrip-wendao` — 携程问道

- **判定：** 不是 MCP（纯 Token 连接器）
- **原因：**
  - 索引类型为 skill-only / 仅有 token-schema.json，没有 MCP 地址。
- **所需凭据：** `WENDAO_API_KEY`
- **等效路径：**
  - Cursor 不读 token-schema.json。可把 WENDAO_API_KEY 放进 Cursor Skill 或某个 MCP 的 env；「携程问道授权」本身没有 MCP 地址可导入。

<a id="netease-mail"></a>

### `netease-mail` — 网易邮箱

- **判定：** 不是 MCP（纯 Token 连接器）
- **原因：**
  - 索引类型为 skill-only / 仅有 token-schema.json，没有 MCP 地址。
- **所需凭据：** `NETEASE_EMAIL_USER`, `NETEASE_EMAIL_PASS`
- **等效路径：**
  - Cursor 不读 token-schema.json。可把 NETEASE_EMAIL_USER, NETEASE_EMAIL_PASS 放进 Cursor Skill 或某个 MCP 的 env；「邮箱授权」本身没有 MCP 地址可导入。
