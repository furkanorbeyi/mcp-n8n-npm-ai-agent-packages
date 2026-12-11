# NPM Registry AI Agent & SDK Packages Tracker — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://registry.npmjs.org/-/v1/search?text=ai-agent&size=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/npm-ai-agent-packages
- **Apify Actor ID:** `furkan_orbeyi/npm-ai-agent-packages`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-npm-ai-agent-packages": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/npm-ai-agent-packages"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "downloads": {
    "monthly": 4345,
    "weekly": 582
  },
  "dependents": 0,
  "updated": "2026-12-08T01:41:36.621Z",
  "searchScore": 980.7365,
  "package": {
    "name": "ai-agent",
    "keywords": [],
    "version": "0.0.0",
    "description": "",
    "sanitized_name": "ai-agent",
    "publisher": {
      "email": "jacoblincool@gmail.com",
      "username": "jacoblincool"
    },
    "maintainers": [
      {
        "email": "jacoblincool@gmail.com",
        "username": "jacoblincool"
      }
    ],
    "license": "MIT",
    "date": "2023-03-16T18:33:18.124Z",
    "links": {
      "homepage": "https://jacoblincool.github.io/ai-agent",
      "repository": "git+https://github.com/JacobLinCool/ai-agent.git",
      "bugs": "https://github.com/JacobLinCool/ai-agent/issues",
      "npm": "https://www.npmjs.com/package/ai-agent"
    }
  },
  "score": {
    "final": 980.7365,
    "detail": {
      "popularity": 1,
      "quality": 1,
      "maintenance": 1
    }
  },
  "flags": {
    "insecure": 0
  },
  "_sourceUrl": "https://registry.npmjs.org/-/v1/search?text=ai-agent&size=25",
  "_extractedAt": "2026-12-11T12:04:01.957Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~npm-ai-agent-packages/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
