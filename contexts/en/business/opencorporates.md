# OpenCorporates

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.08-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
OpenCorporates aggregates company registry information from more than 200 jurisdictions and offers a REST API for querying registrations, directors, officers, and filing histories.

## Data sources
- Official website: https://opencorporates.com/
- Provider: OpenCorporates Ltd.
- Last updated: 2024-08 (daily sync with official company registers)
- Data coverage: Company names, registration numbers, registered addresses, status, officer lists, filing links

## Why this context matters
LLMs can surface outdated or incorrect corporate facts in due diligence scenarios. OpenCorporates provides structured data to verify a company's existence, status, and key personnel, reducing the risk of false positives.

## Integration

### MCP integration (recommended)
> OpenCorporates does not ship an official MCP package. Use the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) against `https://api.opencorporates.com/v0.4`, and wrap operations for company search, jurisdiction filters, and risk tagging. Sharing verified configurations via PR helps others reuse your setup.

### llms.txt
> No `llms.txt` is published at this time.

### API access
```bash
GET https://api.opencorporates.com/v0.4/companies/search?q={company_name}&api_token={token}
```
- Register at https://api.opencorporates.com/documentation/API-Reference to obtain an API token.
- The free tier allows 2,000 calls per month.

## Usage example
```
User: Look up the registration details for OpenAI use opencorporates
AI: OpenCorporates reports that OpenAI, LLC is incorporated in Delaware, United States, has status Active, and registration number ...
```

## Notes
- Some jurisdictions have licensing restrictions that may require a paid plan.
- Responses are JSON with pagination—use the `page` parameter and check ordering rules.
- Follow local data-protection laws when exposing officer information in public outputs.

## License
Open data is released under the Open Database License (ODbL); API usage is governed by the OpenCorporates Terms of Service.
