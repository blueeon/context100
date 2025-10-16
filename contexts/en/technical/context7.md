# Context7 Code Documentation Service

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.12-blue)]()
[![Integration](https://img.shields.io/badge/integration-MCP-purple)]()

## Overview
Context7 by Upstash streams up-to-date official documentation, snippets, and best practices for popular front-end, back-end, and cloud libraries. Its remote MCP server lets LLMs pull versioned API references and working examples to avoid stale answers.

## Data sources
- Official website: https://context7.com/
- Provider: Upstash, Inc.
- Last updated: 2024-12 (ongoing releases of the `@upstash/context7-mcp` package)
- Data coverage: API references, configuration guides, FAQs, and curated code samples for widely used open-source projects

## Why this context matters
Code assistants often cite outdated interfaces from older training data. Context7 synchronizes daily with upstream documentation, supplying prompts with the current API signatures and complete examples to reduce hallucinations and compatibility issues.

## Integration

### MCP integration (recommended)
```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```
- The hosted endpoint does not require an API key by default; add the `CONTEXT7_API_KEY` header for higher rate limits.
- Run `npx -y @upstash/context7-mcp` locally if you prefer a stdio transport.

<summary><b>Install In Claude</b></summary>
```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```
<summary><b>Install In ChatGPT</b></summary>
Open **Settings → Connectors → Create custom connector**, name it `Context7`, and set the URL to `https://mcp.context7.com/mcp` with `No authentication`.

### llms.txt
> Context7 has not published an `llms.txt`.

### API access
> Context7 does not expose a public GET API without headers; use the MCP tool instead.

## Usage example
```
User: Generate an Edge middleware compatible with Next.js 15 use context7
AI: Based on Context7's Next.js documentation, include `NextResponse.rewrite` in `middleware.ts` and check cookies ...
```

## Notes
- Anonymous access is rate-limited; request a Context7 API key for heavy workloads.
- Responses may contain Markdown elements and code blocks—preserve formatting in answers.
- Some enterprise or private repository entries require linked GitHub authorization before they can be retrieved.

## License
The Context7 MCP server is open sourced under MIT; underlying documentation follows each project's original license.
