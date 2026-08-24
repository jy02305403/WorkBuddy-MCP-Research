# CLI 连接器

[← 返回总览](总览.md)

不是 MCP。只有 `cli.json`，没有 MCP 地址或 stdio 进程。Cursor 不读 `cli.json`。可在本机安装对应 CLI 并登录后，用 Skill 或终端调用。

## 已验证示例

### `feishu`（采用）

连接方式：CLI 连接器。明细见 [`feishu`](#feishu)。

- 本章 CLI 负例。磁盘只有 `cli.json` 和 28 个 Skill，没有 `mcp.json`。Cursor 不读 `cli.json`。
- 等效路径已补：本机 `lark-cli`、把 `lark-*` Skill 拷进 Cursor、或另配官方 `@larksuiteoapi/lark-mcp`。无 Cursor Plugin。

`cli.json` 安装 `@larksuite/cli`，命令 `lark-cli`（Windows 为 `lark-cli.cmd`），认证域名 `open.feishu.cn`。本轮未把 `lark-mcp` 写入项目 `.cursor/mcp.json`（负例约定：不把不能当该连接器原样加载的条目配进审计项目 MCP）。

| 检查 | 结果 |
|---|---|
| 磁盘 | 只有 `cli.json` 和 28 个 `lark-*` Skill，没有 `mcp.json` |
| Cursor MCP | 未写入项目 `.cursor/mcp.json`；Cursor 不读 `cli.json`，不能当 MCP 加载 |
| 等效 CLI | `lark-cli.cmd config init` / `auth login --recommend`（认证域名 `open.feishu.cn`） |
| 等效 Skill | 需拷到 Cursor `.cursor/skills/` 或 `~/.cursor/skills/`，仍要本机 `lark-cli` 已登录 |
| 旁路 MCP / Plugin | 官方 `@larksuiteoapi/lark-mcp` 要 app_id/app_secret，与本 CLI 连接器不是同一配置；无 Cursor Plugin |

| 连接器 ID | 名称 | 认证域名 | CLI 命令 | 运行时 | 认证方式 | 描述 |
|---|---|---|---|---|---|---|
| [77ircloud](#77ircloud) | 铱云AI供应链 | `openapi.77ircloud.com` | `ircloud-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [awesun](#awesun) | 向日葵远程控制 | `cc.sunlogin.oray.com` | `awesun-cli` | Node >= 18 | 二维码登录 | CLI 连接器，不是 MCP |
| [cnb-api](#cnb-api) | CNB | `cnb.cool` | `cnb` (cnb-cli) | Node >= 22 | CLI 登录 | CLI 连接器，不是 MCP |
| [dingtalk](#dingtalk) | 钉钉 | `login.dingtalk.com` | `dws` (dingtalk-workspace-cli) | Node >= 16 | CLI 登录 | CLI 连接器，不是 MCP |
| [feishu](#feishu) | 飞书 | `open.feishu.cn` / `accounts.feishu.cn` | `lark-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [tmeet](#tmeet) | 腾讯会议 | `meeting.tencent.com` | `tmeet` | Node >= 14 | CLI 登录 | CLI 连接器，不是 MCP |
| [wecom](#wecom) | 企业微信 | `work.weixin.qq.com` | `wecom-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [tencentads](#tencentads) | 腾讯营销投放 | `ad.qq.com` | `tencentads-cli` | Node >= 20 | CLI 登录 | CLI 连接器，不是 MCP |
| [zsxq](#zsxq) | 知识星球 | `garden.zsxq.com` | `zsxq-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [lemonclaw](#lemonclaw) | 柠檬云 | `www.ningmengyun.com` | `lemonclaw-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [lovrabet-cli](#lovrabet-cli) | Lovrabet CLI | `user.lovrabet.com` | `lovrabet` | Node >= 20 | 设备码 | CLI 连接器，不是 MCP |
| [miaoda](#miaoda) | 秒哒应用搭建 | `www.miaoda.cn` | `miaoda-cli` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [shanlong-claw](#shanlong-claw) | 商龙经营洞察 | `sly.tcsl.com.cn` | `sl` (slclaw) | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [tc-chengxin](#tc-chengxin) | 同程程心 | `m.ly.com` | `tc-chengxin` | Node >= 18 | CLI 登录 | CLI 连接器，不是 MCP |
| [textin-xparse](#textin-xparse) | TextIn xParse·智能文档解析 | `api.textin.com` | `xparse-cli` |  | 设备码 | CLI 连接器，不是 MCP |
| [wps-knowledgebase](#wps-knowledgebase) | WPS知识库 | `zhishi.wps.cn` | `kwiki-cli` | Node >= 16 | CLI 登录 | CLI 连接器，不是 MCP |
| [emr-query](#emr-query) | 腾讯云EMR | `cloud.tencent.com` | `tccli` | Python >= 3.11 | CLI 登录 | CLI 连接器，不是 MCP |

**各连接器明细**

<a id="77ircloud"></a>

### `77ircloud` — 铱云AI供应链

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「铱云AI供应链」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="awesun"></a>

### `awesun` — 向日葵远程控制

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「向日葵远程控制」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="cnb-api"></a>

### `cnb-api` — CNB

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「CNB」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="dingtalk"></a>

### `dingtalk` — 钉钉

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - 本机安装钉钉 CLI 并登录后，用 Cursor Skill 或终端调用；或另配钉钉社区 MCP。

<a id="feishu"></a>

### `feishu` — 飞书

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - CLI：`npm install -g @larksuite/cli`，Windows 用 `lark-cli.cmd config init` 与 `lark-cli.cmd auth login --recommend`（认证域名 `open.feishu.cn`）。
  - Skill：WorkBuddy 里有 28 个 `lark-*` Skill，`metadata.requires.bins` 为 `lark-cli`。Cursor 不会自动加载，需拷到 `.cursor/skills/` 或 `~/.cursor/skills/`，仍要本机 CLI 已登录。
  - 旁路 MCP：飞书开放平台官方 `@larksuiteoapi/lark-mcp`（stdio，要 app_id/app_secret），与这条 CLI 连接器不是同一配置。没有 Cursor Dashboard Plugin。
- **验证记录：**
  - 本章 CLI 负例。磁盘只有 `cli.json` 和 28 个 Skill，没有 `mcp.json`。Cursor 不读 `cli.json`。
  - 等效路径已补：本机 `lark-cli`、把 `lark-*` Skill 拷进 Cursor、或另配官方 `@larksuiteoapi/lark-mcp`。无 Cursor Plugin。

| 检查 | 结果 |
|---|---|
| 磁盘 | 只有 `cli.json` 和 28 个 `lark-*` Skill，没有 `mcp.json` |
| Cursor MCP | 未写入项目 `.cursor/mcp.json`；Cursor 不读 `cli.json`，不能当 MCP 加载 |
| 等效 CLI | `lark-cli.cmd config init` / `auth login --recommend`（认证域名 `open.feishu.cn`） |
| 等效 Skill | 需拷到 Cursor `.cursor/skills/` 或 `~/.cursor/skills/`，仍要本机 `lark-cli` 已登录 |
| 旁路 MCP / Plugin | 官方 `@larksuiteoapi/lark-mcp` 要 app_id/app_secret，与本 CLI 连接器不是同一配置；无 Cursor Plugin |


<a id="tmeet"></a>

### `tmeet` — 腾讯会议

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - 本机安装腾讯会议 CLI 并登录后，用 Cursor Skill 或终端调用。

<a id="wecom"></a>

### `wecom` — 企业微信

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - 本机安装企业微信 CLI 并登录后，用 Cursor Skill 或终端调用；或另配该产品 MCP。

<a id="tencentads"></a>

### `tencentads` — 腾讯营销投放

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「腾讯营销投放」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="zsxq"></a>

### `zsxq` — 知识星球

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「知识星球」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="lemonclaw"></a>

### `lemonclaw` — 柠檬云

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「LemonClaw」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="lovrabet-cli"></a>

### `lovrabet-cli` — Lovrabet CLI

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「Lovrabet CLI」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="miaoda"></a>

### `miaoda` — 秒哒应用搭建

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「秒哒应用搭建」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="shanlong-claw"></a>

### `shanlong-claw` — 商龙经营洞察

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「商龙经营洞察」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="tc-chengxin"></a>

### `tc-chengxin` — 同程程心

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「同程程心」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="textin-xparse"></a>

### `textin-xparse` — TextIn xParse·智能文档解析

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「TextIn xParse·智能文档解析」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="wps-knowledgebase"></a>

### `wps-knowledgebase` — WPS知识库

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「WPS知识库」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。

<a id="emr-query"></a>

### `emr-query` — 腾讯云EMR

- **判定：** 不是 MCP（CLI 连接器）
- **原因：**
  - 只有 cli.json，没有 MCP 地址或 stdio 进程，Cursor 无法作为 MCP 加载。
- **等效路径：**
  - Cursor 不读 cli.json。可在本机安装「弹性MapReduce」CLI 并自行登录后，用 Skill 或终端调用；或另找该产品的 MCP。
