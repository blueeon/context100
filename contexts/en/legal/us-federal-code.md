# US Federal Code (govinfo.gov)

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.09-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
The U.S. Government Publishing Office provides the authoritative digital edition of the United States Code (USC) through govinfo.gov. The API retrieves titles, chapters, and revision history for legal research and compliance automation.

## Data sources
- Official website: https://www.govinfo.gov/
- Provider: U.S. Government Publishing Office
- Last updated: 2024-09 (latest USC release cycle)
- Data coverage: USC titles, chapters, revision records, links to PDF/HTML text

## Why this context matters
LLMs struggle to cite up-to-date federal statutes, especially when language changes frequently. The govinfo API delivers canonical text and amendment history so legal assistants can ground answers in current law.

## Integration

### MCP integration (recommended)
> Govinfo does not currently offer an MCP adapter. Use the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) pointed at `https://api.govinfo.gov`, and configure operations for commonly referenced titles or chapters. If you maintain a verified adapter, please document installation steps in a PR.

### llms.txt
> Govinfo has not published an `llms.txt`. Host your own listing if a static declaration is required.

### API access
```bash
GET https://api.govinfo.gov/uscode/{title}?api_key={your_api_key}&format=json
```
- Request a key at https://api.data.gov/signup/ (govinfo uses the shared data.gov key).
- Responses include metadata and downloadable links that you can expand inline in a chatbot.

## Usage example
```
User: Cite the definition in 26 U.S.C. §61 use govinfo-usc
AI: The govinfo-usc API returns the current text of Title 26, Section 61, defining "gross income" as ...
```

## Notes
- Requesting a data.gov API key raises the courtesy limit to roughly 1,000 requests per hour—cache frequent titles to stay within quota.
- Some sections are distributed as PDF only; plan for OCR or HTML conversions when necessary.
- Pay attention to the `supplement` field to distinguish main editions from cumulative updates.
- Always include a legal disclaimer reminding users to consult an attorney for formal advice.

## License
Works of the U.S. federal government are in the public domain.
