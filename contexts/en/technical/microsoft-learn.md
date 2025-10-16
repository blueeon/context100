# Microsoft Learn Documentation MCP

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.11-blue)]()
[![Integration](https://img.shields.io/badge/integration-MCP-purple)]()

## Overview
The Microsoft Learn MCP server exposes official documentation, code samples, and walkthroughs for Azure, .NET, Dynamics 365, and more. It supports semantic search and content fetch tools so LLMs can stay aligned with Microsoft's latest guidance.

## Data sources
- Official website: https://learn.microsoft.com/
- Provider: Microsoft
- Last updated: 2024-11 (continuous updates during public preview)
- Data coverage: Microsoft Learn articles, API references, CLI commands, and official sample code

## Why this context matters
Microsoft platforms evolve quickly, causing LLMs to suggest outdated CLI syntax or SDK APIs. With the Microsoft Learn MCP server, assistants can search and retrieve current documentation and code snippets to validate implementation steps and cite authoritative references.

## Integration

### MCP integration (recommended)
```json
{
  "mcpServers": {
    "microsoft.docs.mcp": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```
- The hosted endpoint uses streamable HTTP and works with VS Code GitHub Copilot, Claude, Cursor, and other MCP clients.
- To proxy legacy clients, run `npx -y mcp-remote https://learn.microsoft.com/api/mcp` locally.

<summary><b>Install In Claude</b></summary>
```bash
claude mcp add --transport http microsoft_docs_mcp https://learn.microsoft.com/api/mcp
```
<summary><b>Install In ChatGPT</b></summary>
Enable **Settings → Connectors → Developer mode**, click **Create**, name it `Microsoft Learn`, set the URL to `https://learn.microsoft.com/api/mcp`, choose `No authentication`, and trust the app.

### llms.txt
> Microsoft Learn has not published an `llms.txt` file.

### API access
> There is no RESTful GET interface without custom headers; use the MCP tools `microsoft_docs_search` and `microsoft_docs_fetch`.

## Usage example
```
User: Provide the CLI steps to enable managed identity for Azure Container Apps use microsoft.docs.mcp
AI: microsoft.docs.mcp returns the Learn article that walks through running `az containerapp env create` followed by `az containerapp identity assign` ...
```

## Notes
- The service is in public preview; tool availability may change, so refresh `tools/list` as needed.
- An HTTP 405 response indicates you tried to open the endpoint in a browser—connect through an MCP client instead.
- Search results are returned as Markdown; embed them directly in responses and cite the original links.

## License
Content follows the Microsoft Learn Terms of Use; the MCP server implementation is released under MIT.
