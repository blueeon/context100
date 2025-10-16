# Legislation.gov.uk

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.08-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
Legislation.gov.uk, maintained by The National Archives, provides the authoritative corpus of UK Acts of Parliament, secondary legislation, and revision histories for compliance and comparative-law research.

## Data sources
- Official website: https://www.legislation.gov.uk/
- Provider: The National Archives (UK)
- Last updated: 2024-08
- Data coverage: Current and historical statute text, revision markers, downloadable PDF/HTML/XML versions

## Why this context matters
LLMs can confuse current sections with historical versions when reasoning across jurisdictions. Legislation.gov.uk exposes official XML/JSON metadata so developers can request specific revision states and minimize misinterpretation.

## Integration

### MCP integration (recommended)
> No official Legislation.gov.uk MCP adapter exists. Use the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) against the JSON/XML endpoints on `https://www.legislation.gov.uk`, define retrieval commands and parameters, and share validated steps in a PR so others can reuse them.

### llms.txt
> There is no published `llms.txt`. If you maintain a static declaration, host it under your own domain and document it in a PR.

### API access
```bash
GET https://www.legislation.gov.uk/ukpga/{year}/{chapter}/data.json
```
- You can also request `data.xml` or `primary.xml` for structured content.
- No authentication is required; keep requests spaced at least one second apart.

## Usage example
```
User: Compare the original text of Section 19 of the UK Equality Act 2010 use legislation-uk
AI: The legislation-uk JSON shows Section 19 defining "indirect discrimination", stating that ...
```

## Notes
- Some historical documents are PDF-only and may require OCR for text extraction.
- Usage is governed by the UK National Archives' Open Government Licence (OGL).
- Remind users that responses are informational and not a substitute for legal advice.

## License
Open Government Licence v3.0.
