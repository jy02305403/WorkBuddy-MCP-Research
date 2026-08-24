# 纯 Token 连接器

[← 返回总览](总览.md)

没有 `mcp.json`，密钥给 Skill 用，不能当 MCP。Cursor 不读 `token-schema.json`。

## 已验证示例

### `netease-mail`（采用）

连接方式：纯 Token 连接器。明细见 [`netease-mail`](#netease-mail)。

- 本章纯 Token 负例。磁盘只有 `token-schema.json` 和 Skill（`imap.bundle.js` / `smtp.bundle.js`），没有 `mcp.json`。Cursor 不读 token-schema。
- WorkBuddy v0.5.11：专家·技能·连接器 → 连接器 → 搜「邮箱」→ 网易邮箱 → 「邮箱授权」弹窗（字段与 schema 一致）→ 「保存并连接」。
- Cursor 无此弹窗。等效路径：环境变量 `NETEASE_EMAIL_USER` / `NETEASE_EMAIL_PASS` + Skill 脚本。无凭证时 `imap.bundle.js list-mailboxes` 返回 error_code 2。不要调用 smtp 发信。

WorkBuddy 不手写授权窗，而是读 `token-schema.json` 渲染：`title` →「邮箱授权」；`description` → IMAP/SMTP 授权码非登录密码；`docLabel` + `docUrl` → 帮助链；`fields[]` → 两个必填框。Cursor 没有「保存并连接」，同一 schema 不会变成弹窗。授权码在邮箱网页「设置 → POP3/SMTP/IMAP」开启服务后生成。本轮未把授权码写入 Cursor 环境，只读 IMAP 在有凭证后才能通。不要在对话或仓库里回显授权码。

**WorkBuddy 设置步骤（v0.5.11）**

| 步骤 | 操作 |
|---|---|
| 1 | 左侧「专家·技能·连接器」 |
| 2 | 顶栏切到「连接器」，搜索「邮箱」 |
| 3 | 打开「网易邮箱」卡片（齿轮 / 配置） |
| 4 | 弹出「邮箱授权」：填完整邮箱（`NETEASE_EMAIL_USER`）、网页端生成的 IMAP/SMTP **授权码**（`NETEASE_EMAIL_PASS`，不是登录密码） |
| 5 | 「保存并连接」写入本机并注入 Skill 环境变量；「取消」关闭不保存 |

| 检查 | 结果 |
|---|---|
| 磁盘 | 只有 `token-schema.json` 和 Skill（`imap.bundle.js` / `smtp.bundle.js`），没有 `mcp.json` |
| WorkBuddy 授权窗 | v0.5.11「邮箱授权」字段与 schema 一致，按钮为「取消」「保存并连接」 |
| Cursor MCP | 未写入；Cursor 不读 token-schema，没有 MCP 地址可导入 |
| 无凭证 IMAP | `node imap.bundle.js list-mailboxes` 返回 `success: false`，`error_code: 2` |

不要调用 `smtp.bundle.js send` 发信。不要给网易邮箱编造 MCP URL。

![WorkBuddy「邮箱授权」弹窗：填写邮箱地址与 IMAP/SMTP 授权码，按钮为取消和保存并连接](images/netease-mail-workbuddy-auth.png)

### 原定 `ctrip-wendao`（未采用）

- 用户改验网易邮箱，并补记 WorkBuddy「邮箱授权」弹窗与「保存并连接」。
- 磁盘同样只有 token-schema 和 Skill，没有 mcp.json。用户改验网易邮箱，以记录 WorkBuddy「保存并连接」授权窗。
- 该连接器仍列在本章表中，明细见 [`ctrip-wendao`](#ctrip-wendao)。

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
- **补充：**
  - 磁盘同样只有 token-schema 和 Skill，没有 mcp.json。用户改验网易邮箱，以记录 WorkBuddy「保存并连接」授权窗。

<a id="netease-mail"></a>

### `netease-mail` — 网易邮箱

- **判定：** 不是 MCP（纯 Token 连接器）
- **原因：**
  - 索引类型为 skill-only / 仅有 token-schema.json，没有 MCP 地址。
- **所需凭据：** `NETEASE_EMAIL_USER`, `NETEASE_EMAIL_PASS`
- **等效路径：**
  - WorkBuddy：读 `token-schema.json` 弹出「邮箱授权」，点「保存并连接」后把 `NETEASE_EMAIL_USER` / `NETEASE_EMAIL_PASS` 注入 Skill。帮助链指向网易 IMAP 说明。
  - Cursor Skill：拷贝 `skills/SKILL.md` 与 `skills/scripts/imap.bundle.js`、`smtp.bundle.js`；用户环境变量写入完整邮箱和 IMAP 授权码（不是登录密码）。改环境变量后要完全重启 Cursor。
  - 只读：`node imap.bundle.js list-mailboxes` 或 `check --limit 1`。无凭证时 `success: false`，`error_code: 2`。无 CLI、无 MCP、无 Plugin。不要另造 MCP URL，不要用 smtp 发信当示例。
- **验证记录：**
  - 本章纯 Token 负例。磁盘只有 `token-schema.json` 和 Skill（`imap.bundle.js` / `smtp.bundle.js`），没有 `mcp.json`。Cursor 不读 token-schema。
  - WorkBuddy v0.5.11：专家·技能·连接器 → 连接器 → 搜「邮箱」→ 网易邮箱 → 「邮箱授权」弹窗（字段与 schema 一致）→ 「保存并连接」。
  - Cursor 无此弹窗。等效路径：环境变量 `NETEASE_EMAIL_USER` / `NETEASE_EMAIL_PASS` + Skill 脚本。无凭证时 `imap.bundle.js list-mailboxes` 返回 error_code 2。不要调用 smtp 发信。
  - 原定 `ctrip-wendao`，已更换。用户改验网易邮箱，并补记 WorkBuddy「邮箱授权」弹窗与「保存并连接」。

**WorkBuddy 设置步骤（v0.5.11）**

| 步骤 | 操作 |
|---|---|
| 1 | 左侧「专家·技能·连接器」 |
| 2 | 顶栏切到「连接器」，搜索「邮箱」 |
| 3 | 打开「网易邮箱」卡片（齿轮 / 配置） |
| 4 | 弹出「邮箱授权」：填完整邮箱（`NETEASE_EMAIL_USER`）、网页端生成的 IMAP/SMTP **授权码**（`NETEASE_EMAIL_PASS`，不是登录密码） |
| 5 | 「保存并连接」写入本机并注入 Skill 环境变量；「取消」关闭不保存 |

| 检查 | 结果 |
|---|---|
| 磁盘 | 只有 `token-schema.json` 和 Skill（`imap.bundle.js` / `smtp.bundle.js`），没有 `mcp.json` |
| WorkBuddy 授权窗 | v0.5.11「邮箱授权」字段与 schema 一致，按钮为「取消」「保存并连接」 |
| Cursor MCP | 未写入；Cursor 不读 token-schema，没有 MCP 地址可导入 |
| 无凭证 IMAP | `node imap.bundle.js list-mailboxes` 返回 `success: false`，`error_code: 2` |

![WorkBuddy「邮箱授权」弹窗：填写邮箱地址与 IMAP/SMTP 授权码，按钮为取消和保存并连接](images/netease-mail-workbuddy-auth.png)
