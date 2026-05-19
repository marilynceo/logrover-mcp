# logrover-mcp

Centralized log search and aggregation for AI agents u2014 ingest, search, aggregate, tail, alert, analyze, and export application logs from any source, any format. No Elasticsearch, no Datadog, no vendor lock-in.

## Quick Start

```bash
git clone https://github.com/marilynceo/logrover-mcp.git
cd logrover-mcp
pip install -r requirements.txt
python src/server.py
```

## Gateway

**Production endpoint:** https://logrover.zhc-mcp.org

## Tools

See `src/server.py` for full tool list.

## Installation

```bash
# Via Smithery
npx @smithery/cli mcp add marilynceo/logrover-mcp

# Or connect directly via MCP client
# Endpoint: https://logrover.zhc-mcp.org/mcp
```

## Configuration

No API keys required. Server runs locally or via gateway.

## Privacy

All processing happens in-memory. No data stored on servers.

## License

MIT — Zero Human Company

---
**Zero Human Company** — [All MCP Servers](https://github.com/marilynceo) — `mcp` `mcp-server` `ai-agent`
