# WorkBuddy 连接器安装流程与配置文件总览

[← 返回总览](总览.md)

> **生成时间：** 2026-08-25
> **调研方式：** 实地拆解本机 `~/.workbuddy/` 连接器目录（非纯文档转述）
> **市场包目录：** `~/.workbuddy/connectors-marketplace/connectors/`
> **运行态目录：** `~/.workbuddy/connectors/{uuid}/`

---

## 一、连接器包的结构

每个连接器在市场目录下是一个独立文件夹：`~/.workbuddy/connectors-marketplace/connectors/<连接器id>/`，按实现方式分三种形态：

| 形态 | 包内文件 | 例子 |
|---|---|---|
| MCP + Token 型 | `mcp.json` + `token-schema.json` + `skills/` | bugly-token、gangtise-mcp、cisp-mcp、ctrip-wendao |
| CLI 型 | `cli.json` + `skills/` | feishu（lark-cli）、tmeet、dingtalk、cloudbase |
| 纯 MCP 型（免鉴权 / OAuth） | `mcp.json` + `skills/` | kdocs、westock |

另有三种组合模式（来自社区对 WorkBuddy 连接器生态的拆解）：

1. **MCP + Skill**（主流）：AI 通过 MCP 协议调远程/本地服务的工具，如 QQ邮箱、IMA、百度网盘、自选股、EdgeOne。
2. **CLI + Skill**：完全没有 MCP Server，AI 直接在终端敲 CLI 命令，如飞书（lark-cli 被 27 个 SKILL.md 子模块分别指导）、腾讯会议（tmeet）。
3. **MCP + CLI + Skill**（双通道）：AI 和人都能用，如 GitHub（MCP 走 `mcp__github__*`，终端走 `gh`）。

> 关键结论：**连接器 ≠ MCP Server**。飞书和腾讯会议证明连接器可以纯 CLI 实现，完全不需要 MCP。

---

## 二、两个关键配置文件的作用

### 2.1 `token-schema.json` — Token 型连接器的表单定义

定义用户填密钥的表单：标题、说明、`docUrl`（教你去哪拿密钥）、`fields` 数组（字段 key、label、placeholder、类型如 password、是否必填）。

以 bugly-token 为例：

![Bugly token-schema.json 渲染出的连接表单](images/bugly-token-schema-ui.png)

```json
{
  "title": "Bugly 质量概览 MCP 对接配置",
  "docUrl": "https://bugly.tds.qq.com/v2/user/token",
  "docLabel": "如何获取 Bugly Access Token？",
  "fields": [
    {
      "key": "BUGLY_ACCESS_TOKEN",
      "label": "密钥",
      "type": "password",
      "required": true,
      "description": "用于访问 Bugly OpenAPI 的个人访问令牌，将以 Authorization: Bearer 形式注入请求头。"
    }
  ]
}
```

安装时 WorkBuddy 按它渲染表单，用户填的值会替换 `mcp.json` headers 里的占位符，例如：

```json
"headers": { "Authorization": "Bearer ${BUGLY_ACCESS_TOKEN}" }
```

### 2.2 `cli.json` — CLI 型连接器的生命周期定义

以飞书为例，包含五段：

| 字段 | 作用 |
|---|---|
| `runtime` | 运行时要求（如 node >= 18） |
| `init` | 安装命令（`npm install -g @larksuite/cli`），按 darwin/linux/win32 分别定义 |
| `versionCheck` | 校验 CLI 版本不低于 `minVersion`（飞书要求 >= 1.0.89） |
| `auth` | 鉴权步骤数组，每步带 command、`skipIf`（已配置则跳过）、`authWaitForExit`、`authUrlDomain`（允许打开的授权域名，如 open.feishu.cn / accounts.feishu.cn） |
| `unAuth` / `status` | 登出和状态检测命令，`statusMatchJson` 判断是否已登录（如 `{"identity": "user"}`） |

安装时 WorkBuddy 依次执行：**init → versionCheck → auth**，鉴权在 CLI 自带的浏览器流程里完成。

---

## 三、完整安装流程

1. 用户在连接器管理页点「连接」，WorkBuddy 读取市场包内对应配置。
2. 按类型走鉴权：
   - **Token 型**：按 `token-schema.json` 渲染表单收密钥；
   - **CLI 型**：跑 `cli.json` 命令安装并登录；
   - **OAuth 型**：走浏览器 Authorization Code + PKCE 流程（WorkBuddy 全程零接触用户密码，只拿提供方签发的 access_token / refresh_token）。
3. 凭据用 **aes-256-gcm + hkdf-sha256** 加密后写入运行态实例目录 `~/.workbuddy/connectors/{uuid}/`。
4. 连接器的 `SKILL.md` 安装到 `~/.workbuddy/connectors/skills/connector-xxx/`。
5. 内置的 **connector-proxy**（本地 HTTP Server，如 `http://127.0.0.1:64274/mcp`）聚合所有已连接 MCP Server，调 `tools/list` 把工具以 `mcp__<连接器id>__` 前缀注册进会话；调用时代理自动注入凭据，**密钥不经过 LLM**。

---

## 四、涉及的全部配置文件清单

### 市场包层（静态，随安装包/市场下发）

| 文件 | 位置 | 作用 |
|---|---|---|
| `mcp.json` | 市场包目录 | MCP 连接模板：url、type（streamableHttp/sse/stdio）、headers（鉴权头模板）、timeout |
| `token-schema.json` | 市场包目录 | Token 型连接器的填密钥表单定义 |
| `cli.json` | 市场包目录 | CLI 型连接器的 init / versionCheck / auth / unAuth / status 命令 |
| `skills/SKILL.md` | 市场包 skills/ | 给模型看的使用说明（可有可无，不影响功能发现） |

### 运行态层（用户实例化后生成，`~/.workbuddy/connectors/{uuid}/`）

| 文件 | 作用 |
|---|---|
| `mcp.json` | 实例化后的连接配置（url、headers、timeout） |
| `connector-states.v3.json` | 启用状态（enabled / everConnected / userDisabled）+ 加密后的 Authorization 头（headerOverrides）+ 加密元数据 |
| `.credentials.v3.json` | 加密的 OAuth / Token 凭据 |
| `.master.key` | 本地解密密钥（与凭证同目录，磁盘安全依赖系统 ACL / BitLocker / 锁屏） |

### 其他相关

| 文件 | 作用 |
|---|---|
| `~/.workbuddy/connectors/default/mcp.json` | 内置连接器连接模板清单（默认全部 disabled） |
| `~/.workbuddy/mcp.json` | 用户手动添加的自定义 MCP 服务器（注意：不是 `.mcp.json`） |
| `.mcp.json`（CodeBuddy Code 侧） | 只含一个 connector-proxy 聚合端点，CodeBuddy 进程视角只见 1 个 MCP 端点 |
| `~/.workbuddy/connectors/skills/connector-xxx/SKILL.md` | 已安装连接器的模型使用说明 |

---

## 五、架构要点

### 5.1 三层功能定义

- **第一层（app.asar 内置清单）**：连接器目录、id、显示名、图标、authType（Token / OAuth）——只管"有哪些连接器、怎么鉴权"。
- **第二层（本地用户目录）**：mcp.json、states、credentials——只管"怎么连"。
- **第三层（远端 MCP Server）**：**唯一的功能源头**。`tools/list` 运行时动态返回工具名 + 描述 + JSON 参数 Schema。服务器改了工具，客户端零配置更新。

> SKILL.md 只是额外文档：GitHub 的一句话、WeStock 的几十行，差的是作者愿意写多少指南，不是功能发现机制不同。能力定义跟 SKILL.md 完全无关。

### 5.2 Token 加密存储 vs 明文传输

- **落盘（at rest）**：密文。aes-256-gcm + hkdf-sha256，密钥在 `.master.key`，每条凭据独立加密并绑定 userIdCheck。
- **传输（in transit）**：内存解密后明文塞进 HTTPS 请求头 `Authorization: Bearer <token>`。服务器只收到它当初签发的原始 token，完全不感知本地加密。
- **边界**：`.master.key` 与加密凭证同目录，同时泄露即可恢复明文。真正兜底的是 Windows 账户 ACL + BitLocker + 人离锁屏。

### 5.3 connector-proxy 的职责

单一连接点、动态上下线（用户点"连接"新增工具 / 点"断开"移除）、安全边界（代理注入凭据，AI 接触不到密钥原文）、工具命名前缀隔离（`mcp__<id>__`，避免冲突）、disabledTools 中心化控制、协议适配（stdio/SSE/HTTP 对上层统一为 HTTP）。

### 5.4 工具调用流程（以查股价为例）

1. 用户说"查股票" → AI 匹配 skill 触发词
2. AI 调 `ToolSearch`（关键词搜工具名索引）→ 代理向 MCP Server 取完整 JSON Schema
3. AI 拿到 Schema、构造参数，调 `DeferExecuteTool` 桥接
4. 代理注入 OAuth Token → 转发到 MCP Server → 执行 `tools/call`
5. 结果返回 → AI 整理展示

---

## 六、如何把自己的业务做成连接器

思路：把接口文档直接扔给 WorkBuddy（例如"帮我把这个 CRM 系统创建成 WorkBuddy 的连接器，输出改造方案并实现"），WorkBuddy 会创建子 Agent 分别解读业务系统和连接器实现方式，然后按上述包结构生成 `mcp.json` / `token-schema.json`（或 `cli.json`）/ `skills/SKILL.md`。

> 注意：这只针对 WorkBuddy。若要跨 AI Agent 通用，优先把业务做成标准 MCP Server。
