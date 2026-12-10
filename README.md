# 📝 contractOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**DORA Execution MCP Server** | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-10-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/contract/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "contractoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/contract/mcp/"]
    }
  }
}
```

## Tools (10)

| Tool | Description |
|------|-------------|
| `register_contract` | Add or update an ICT third-party contract. Tracks all DORA Art. 30 mandatory cla |
| `list_contracts` | List contracts with optional filters. |
| `clause_check` | Validate a contract against all DORA Art. 30 mandatory clauses (standard + CIF). |
| `subcontracting_chain` | Map and assess the subcontracting chain of a contract (RTS on subcontracting). |
| `exit_readiness` | Evaluate exit plan readiness for a contract — Art. 28(8) exit strategies. |
| `cif_analysis` | Analyze all Critical/Important Function contracts for enhanced Art. 30(3) requir |
| `contract_gaps` | Identify missing mandatory clauses across all contracts. |
| `contract_scoring` | Red-flag risk scoring: exit risk, lock-in, jurisdiction, subcontracting gaps. |
| `contract_expiry` | Upcoming contract expirations and renewal deadlines. |
| `health_check` | Server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

contractOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/contract/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
