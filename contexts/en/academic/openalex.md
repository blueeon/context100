# OpenAlex

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.11-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
OpenAlex is an open scholarly knowledge graph that links papers, authors, institutions, journals, and research concepts. Its REST-style API makes it easy to explore citation relationships and emerging trends.

## Data sources
- Official website: https://openalex.org/
- Provider: OurResearch (non-profit)
- Last updated: 2024-11 (daily incremental updates)
- Data coverage: Work metadata, DOIs, citation counts, subject classifications, open-access status

## Why this context matters
LLMs often fail to confirm whether a cited paper exists or reflects the latest scholarship. The OpenAlex API exposes structured, DOI-level data so responses can include precise sources and verified citation counts.

## Integration

### MCP integration (recommended)
> No official OpenAlex MCP adapter exists yet. Point the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) at `https://api.openalex.org` and preconfigure common filters (for example `filter=concepts.id:C41008148` for artificial intelligence). Contributions of tested adapters are welcome.

### llms.txt
> OpenAlex has not released an `llms.txt`. Host your own mirror if your deployment requires it.

### API access
```bash
GET https://api.openalex.org/works?search={query}&filter=from_publication_date:2020-01-01
```
- Authentication is not required, but follow the documented `User-Agent` and rate limits for heavy usage.
- Responses are paginated JSON with `_rel` links—iterate through them to gather full result sets.

## Usage example
```
User: List the top 2023 papers on chain-of-thought prompting use openalex
AI: OpenAlex returns works such as "Chain-of-Thought Prompting Elicits Reasoning" with citation counts of ...
```

## Notes
- The API uses cursor-based pagination; include `cursor=*` to traverse additional pages.
- Cite publication year and DOI explicitly in your responses.
- Use the `open_access` field to surface links to full texts when available.

## License
OpenAlex data is dedicated to the public domain under CC0 1.0.
