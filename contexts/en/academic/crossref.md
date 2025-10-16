# Crossref REST API

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.09-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
The Crossref REST API exposes DOI metadata for journals, conference papers, books, and preprints around the world. It powers the citation graph that most scholarly discovery services rely on.

## Data sources
- Official website: https://www.crossref.org/services/metadata-delivery/rest-api/
- Provider: Crossref (DOI registration agency)
- Last updated: 2024-09 (continuously refreshed)
- Data coverage: DOI, titles, authors, publication venues, citation counts, reference lists

## Why this context matters
LLMs frequently hallucinate DOIs or cite non-existent papers. Using the Crossref API lets a chatbot validate DOIs and fetch authoritative metadata so responses include verifiable citation links.

## Integration

### MCP integration (recommended)
> Crossref has not published an official MCP adapter. Use the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) against `https://api.crossref.org`, and wrap DOI validation or citation-formatting operations inside your custom tools. Review Crossref's API etiquette before hosting a public MCP endpoint.

### llms.txt
> Crossref has not released an `llms.txt`. Community contributions are welcome.

### API access
```bash
GET https://api.crossref.org/works?query={keywords}&mailto={contact_email}
```
- Include the `mailto` parameter so Crossref can identify your client.
- Use filters such as `filter=from-pub-date:2023-01-01` to limit the result window.

## Usage example
```
User: Find 2022 survey papers on diffusion models use crossref
AI: Crossref returns DOI 10.1109/TPAMI.2022.xxxxx, a survey published in ...
```

## Notes
- The API paginates 20 items by default; increase the `rows` parameter if needed.
- Citation counts are maintained by Crossref and may differ from Google Scholar or other platforms.
- Follow Crossref's polite usage policy and stay under 50 requests per second.

## License
Crossref metadata is dedicated to the public domain under CC0 1.0.
