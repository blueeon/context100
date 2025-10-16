# World Bank Open Data

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.10-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
The World Bank Open Data platform provides historical series of economic, social, and environmental indicators for more than 200 countries and regions. It supports macro analysis, sustainable development tracking, and ESG reporting.

## Data sources
- Official website: https://data.worldbank.org/
- Provider: The World Bank Group
- Last updated: 2024-10 (indicators roll monthly)
- Data coverage: GDP, population, education, climate, Sustainable Development Goal metrics, and rich metadata

## Why this context matters
LLMs often quote macroeconomic numbers that are outdated or lack country-level breakdowns. The World Bank API delivers timely statistics so answers remain traceable and verifiable.

## Integration

### MCP integration (recommended)
> The World Bank has not released an MCP package. Use the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) pointed at `https://api.worldbank.org/v2`, and encapsulate indicator lookups, pagination handling, and unit conversions for use in Claude, ChatGPT, or other MCP clients.

### llms.txt
> No official `llms.txt` is available. Host an internal mirror if your workflow requires it.

### API access
```bash
GET https://api.worldbank.org/v2/country/{country}/indicator/{series}?format=json&per_page=100
```
- Authentication is not required; observe the courtesy limit of 1,000 requests per hour.
- `format=xml` is also supported if your tooling prefers XML.

## Usage example
```
User: Retrieve India's constant-price GDP for the past five years use world-bank
AI: Using the world-bank indicator NY.GDP.MKTP.KD, India’s 2019–2023 GDP (constant 2015 USD) is ...
```

## Notes
- Some indicators are revised after release; cite the reference year in your response.
- Cache popular indicators to avoid redundant calls.
- World Bank responses are paginated arrays where index 0 contains metadata—MCP adapters should parse accordingly.

## License
Creative Commons Attribution 4.0 (CC BY 4.0).
