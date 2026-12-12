# Jvlang AI Relay Monitor — Remote Streamable HTTP MCP

> **2026-12-12 Data Scope (`alive.json`)**: Automated daily monitoring covers **776** third-party AI API relays — **356** stable, **7** recent down, **410** multi-day outage warnings, and **3** insufficient evidence.
>
> **Important Boundary / 重要边界声明**: Website reachability or quote updates do **not** guarantee API call success, billing consistency, or fund safety; a single outage does **not** equal a rug-pull. This MCP and website provide read-only objective status and public quote summaries only, with no safety guarantee or subjective ranking. Never paste real API keys into any web tool or prompt.
> （官网可达不代表 API 调用通过、计费一致或资金安全；单次失联不等于跑路。请勿在任何网页工具或提示词中填写真实 API Key。）

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.2EU55%2Fjvlang--relay--monitor-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.2EU55%2Fjvlang-relay-monitor/versions/latest)
[![MCP Manifest](https://img.shields.io/badge/MCP_Manifest-server.json-7c3aed)](https://jvlangai.com/.well-known/mcp/server.json)
[![Live Uptime Board](https://img.shields.io/badge/Live_Board-jvlangai.com%2Falive-0f766e)](https://jvlangai.com/alive?utm_campaign=g1030-04)

## 1. Zero-Install Endpoint & Discovery

- **Streamable HTTP Endpoint**: `https://jvlangai.com/mcp` (JSON-RPC 2.0, `POST`, unauthenticated, `readOnlyHint: true`, zero key upload)
- **Official Registry ID**: `io.github.2EU55/jvlang-relay-monitor`
- **Well-Known Discovery**: `https://jvlangai.com/.well-known/mcp/server.json`
- **Canonical Live Board**: [https://jvlangai.com/alive](https://jvlangai.com/alive?utm_campaign=g1030-04)

## 2. One-Line Setup (Claude Code / Cursor / Windsurf / VS Code)

### Claude Code CLI
```bash
claude mcp add --transport http jvlang-relay-monitor https://jvlangai.com/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "jvlang-relay-monitor": {
      "url": "https://jvlangai.com/mcp"
    }
  }
}
```

### Windsurf (`mcp_config.json`)
```json
{
  "mcpServers": {
    "jvlang-relay-monitor": {
      "serverUrl": "https://jvlangai.com/mcp"
    }
  }
}
```

## 3. Read-Only MCP Tools (`3` Tools)

All tools are stateless and read-only (`readOnlyHint: true`, no API key required):

| Tool Name | Read-Only | Purpose |
| :--- | :---: | :--- |
| `check_relay_status` | Yes | Query daily automated uptime status, consecutive OK/fail days, public quote count, and canonical verification URL by provider domain or name. |
| `get_cheapest_model` | Yes | Return objective public pricing summary (same-station, same-group, same-currency) and up to 10 stable online relays for a model slug or keyword. |
| `list_stable_relays` | Yes | List top stable online AI API relays from the latest daily automated check, optionally filtered by model family (`all` / `claude` / `gpt` / `gemini` / `deepseek`). |

## 4. Zero-Upload Developer Utilities (Browser-Side, No Key Required)

All tools below run locally in the browser — **do not enter real API keys**:

- **Pre-Top-Up Status Check / 充值前核实官网与报价状态**: [Live Survival Board (`/alive`)](https://jvlangai.com/alive?utm_campaign=g1030-04)
- **Actual Cost per Balance Unit / 余额实际成本换算**: [API Cost & Balance Calculator (`/guides/api-cost#calculator`)](https://jvlangai.com/guides/api-cost?utm_campaign=g1030-04#calculator)
- **FX Rate & Group Multiplier Check / 充值汇率与分组倍率换算**: [Relay Rate Auditor (`/tools/relay-rate-auditor`)](https://jvlangai.com/tools/relay-rate-auditor?utm_campaign=g1030-04)
- **n8n / Dify / Coze `/v1` 404 Path Fix / 工作流接入排错**: [Workflow Relay Config (`/tools/workflow-relay-config`)](https://jvlangai.com/tools/workflow-relay-config?utm_campaign=g1030-04)

## 5. Official Cloud & Account Reference (Commercial / Affiliate Disclosure)

> **Disclosure / 商业披露**: The official cloud links below may contain partner or affiliate attribution. Commercial links are physically separated from organic uptime rankings and do not influence relay monitoring scores or provide any safety guarantee.

- **Aliyun Bailian Coding Plan** (Official Cloud · Partner/Affiliate): [jvlangai.com/go/aliyun-coding-plan](https://jvlangai.com/go/aliyun-coding-plan)
- **Tencent Cloud WorkBuddy / HAI** (Official Cloud · Partner/Affiliate): [jvlangai.com/go/tencent-cloud-cps](https://jvlangai.com/go/tencent-cloud-cps)
- **Zhipu BigModel Coding Plan** (Official Cloud · Partner/Affiliate): [jvlangai.com/go/zhipu-coding-plan](https://jvlangai.com/go/zhipu-coding-plan)
- **Ready-to-Use Account Price Reference / 成品号参考**: [jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_campaign=g1030-04) (Support WeChat / 客服微信: `Fi1oveafs`, nickname `2EU5`)

## 6. FAQ

1. **Does `https://jvlangai.com/mcp` require or log my API keys?**
   No. It is a stateless, unauthenticated read-only endpoint querying public availability and pricing summaries only.
2. **Why does `get_cheapest_model` cap results at 10 relays?**
   To keep IDE context windows lean and avoid bulk scraping; visit [jvlangai.com/alive](https://jvlangai.com/alive?utm_campaign=g1030-04) for full filters and evidence breakdown.
3. **Can I run a local CLI/stdio tool instead?**
   Yes, see [2EU55/jvlang-relay-cli](https://github.com/2EU55/jvlang-relay-cli).
4. **Is this GDPR-safe for EEA (EU) developers?**
   Yes — zero user credentials, zero prompt logging, and zero client-side key collection.

---
*Canonical live monitoring & evidence breakdown: [https://jvlangai.com/alive](https://jvlangai.com/alive?utm_campaign=g1030-04)*
