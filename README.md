# 连接器映射

WorkBuddy 连接器按类型拆成的章节目录。先看总览和连接器描述，再进各章查地址和 Cursor 片段。

本目录由 `scripts/split_connector_docs.py` 整文件生成。验证记录（含检查 / 结果、截图）来自 `docs/examples/verified.json`。伙伴 / 渠道 URL 标识来自 `docs/examples/workbuddy-partners.json`。是否财税相关来自 `docs/examples/finance-related.json`。改了该清单、`out/WorkBuddy连接器地址总览.md` 或 `out/连接器映射的总览.md` 之后，必须重新跑生成脚本，不要手改本章节。

- [总览.md](总览.md) — 章节标题、统计、概述、示例 ID
- [01-workbuddy连接器描述.md](01-workbuddy连接器描述.md) — 包结构、配置文件、安装流程
- 带序号的 `0x-*.md` — 该类型的连接器表与明细；抽样状态在表的「验证」列，记录（含检查 / 结果）写在对应连接器明细
- [09-连接器列表汇总.md](09-连接器列表汇总.md) — 02–08 列表合一，含类型与是否财税相关
- 截图在 [`images/`](images/)
- 含 Cursor 映射的完整速查仍在上级 [`WorkBuddy连接器地址总览-含Cursor映射.md`](../WorkBuddy连接器地址总览-含Cursor映射.md)

## 文件

| 文件 | 数量 | 说明 |
|---|---|---|
| [总览.md](总览.md) | — | 章节标题、统计、概述 |
| [01-workbuddy连接器描述.md](01-workbuddy连接器描述.md) | — | 包结构、配置文件、安装流程 |
| [02-可直连.md](02-可直连.md) | 47 | 远程 URL / OAuth，含 agent-mail |
| [03-只需填Key.md](03-只需填Key.md) | 16 | 远程 URL + 密钥 |
| [04-WorkBuddy专用头.md](04-WorkBuddy专用头.md) | 2 | 金山文档、福帮手 |
| [05-MCP本地stdio.md](05-MCP本地stdio.md) | 9 | 本机 npx |
| [06-CLI连接器.md](06-CLI连接器.md) | 17 | 不是 MCP |
| [07-Token认证连接器.md](07-Token认证连接器.md) | 2 | 不是 MCP |
| [08-无法作为MCP.md](08-无法作为MCP.md) | 2 | 依赖 WorkBuddy 注入 |
| [09-连接器列表汇总.md](09-连接器列表汇总.md) | 95 | 各章列表合一；含类型、是否财税相关 |

**MCP 合计 76，合计 95。**
