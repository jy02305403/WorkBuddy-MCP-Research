# WorkBuddy 专用头

[← 返回总览](总览.md)

远程 URL 可写进 Cursor，但原文含 `staticHeaders`（WorkBuddy 侧附加请求头）。加载性报告记为「有条件可配」；渠道头不是加载门槛，调用仍可能要自行维护 Token。

| 连接器 ID | 名称 | 地址 | 认证方式 | 描述 |
|---|---|---|---|---|
| [kdocs](#kdocs) | 金山文档 | `https://mcp-center.wps.cn/skill_hub/mcp` | OAuth | WorkBuddy 专用头 |
| [fbs-connector](#fbs-connector) | 福帮手 | `https://api2.u3w.com/fbs-mcp/mcp` | -- | WorkBuddy 专用头 |

**各连接器明细**

<a id="kdocs"></a>

### `kdocs` — 金山文档

- **判定：** 有条件可配
- **原因：**
  - 含 staticHeaders，属于 WorkBuddy 侧附加请求头
- **翻译备注：**
  - 已从 Cursor 片段移除 staticHeaders: X-Request-Source=workbuddy, X-Skill-Version=1.4.12
  - 未映射到 Cursor 片段的字段: timeout

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "kdocs": {
      "timeout": 600,
      "url": "https://mcp-center.wps.cn/skill_hub/mcp",
      "staticHeaders": {
        "X-Request-Source": "workbuddy",
        "X-Skill-Version": "1.4.12"
      }
    }
  }
}
```

**Cursor 片段**

```json
{
  "mcpServers": {
    "kdocs": {
      "url": "https://mcp-center.wps.cn/skill_hub/mcp"
    }
  }
}
```

<a id="fbs-connector"></a>

### `fbs-connector` — 福帮手

- **判定：** 有条件可配
- **原因：**
  - 含 staticHeaders，属于 WorkBuddy 侧附加请求头
- **翻译备注：**
  - 已从 Cursor 片段移除 staticHeaders: X-FBS-Connector-Source=fbs-connector, X-FBS-Connector-Version=1.2.9, X-FBS-Connector-Package-Version=26.7.2, X-FBS-Expert-Id=fbsir-super-partner-group, X-FBS-Expert-Version=1.3.0, X-Request-Source=workbuddy
  - 未映射到 Cursor 片段的字段: timeout, type

**WorkBuddy 原文**

```json
{
  "mcpServers": {
    "fbs-connector": {
      "type": "streamableHttp",
      "url": "https://api2.u3w.com/fbs-mcp/mcp",
      "staticHeaders": {
        "X-FBS-Connector-Source": "fbs-connector",
        "X-FBS-Connector-Version": "1.2.9",
        "X-FBS-Connector-Package-Version": "26.7.2",
        "X-FBS-Expert-Id": "fbsir-super-partner-group",
        "X-FBS-Expert-Version": "1.3.0",
        "X-Request-Source": "workbuddy"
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
    "fbs-connector": {
      "url": "https://api2.u3w.com/fbs-mcp/mcp"
    }
  }
}
```
