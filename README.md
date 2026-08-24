# 连接器映射

WorkBuddy 连接器按类型拆成的章节目录。先看总览，再进各章查地址和 Cursor 片段。

本目录由 `scripts/split_connector_docs.py` 整文件生成。验证记录（含检查 / 结果、截图）来自 `docs/examples/verified.json`。改了该清单或 `out/WorkBuddy连接器地址总览.md` 之后，必须重新跑生成脚本，不要手改本章节。

- [总览.md](总览.md) — 章节标题、统计、概述、示例 ID
- 带序号的 `0x-*.md` — 该类型的连接器表与明细；已验证示例在章内「已验证示例」（含检查 / 结果）
- 截图在 [`images/`](images/)
- 含 Cursor 映射的完整速查仍在上级 [`WorkBuddy连接器地址总览-含Cursor映射.md`](../WorkBuddy连接器地址总览-含Cursor映射.md)

## 文件

| 文件 | 数量 | 说明 |
|---|---|---|
| [总览.md](总览.md) | — | 章节标题、统计、概述 |
| [01-可直连.md](01-可直连.md) | 47 | 远程 URL / OAuth，含 agent-mail |
| [02-只需填Key.md](02-只需填Key.md) | 16 | 远程 URL + 密钥 |
| [03-WorkBuddy专用头.md](03-WorkBuddy专用头.md) | 2 | 金山文档、福帮手 |
| [04-MCP本地stdio.md](04-MCP本地stdio.md) | 9 | 本机 npx |
| [05-CLI连接器.md](05-CLI连接器.md) | 17 | 不是 MCP |
| [06-Token认证连接器.md](06-Token认证连接器.md) | 2 | 不是 MCP |
| [07-无法作为MCP.md](07-无法作为MCP.md) | 2 | 依赖 WorkBuddy 注入 |

**MCP 合计 76，合计 95。**
