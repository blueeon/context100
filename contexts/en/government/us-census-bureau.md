# US Census Bureau APIs

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.07-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
The U.S. Census Bureau publishes dozens of open APIs that cover demographics, the Economic Census, and the American Community Survey (ACS). The datasets underpin public policy analysis and site selection studies.

## Data sources
- Official website: https://www.census.gov/data/developers.html
- Provider: U.S. Census Bureau
- Last updated: 2024-07 (ACS 5-year 2023 release)
- Data coverage: Population, housing, economic indicators, geographic hierarchies, ACS estimates

## Why this context matters
LLMs often output outdated or imprecise population statistics for the United States. The Census APIs provide fine-grained geography and current estimates, enabling policy briefs or business planning tools to ground answers in authoritative figures.

## Integration

### MCP integration (recommended)
> The Census Bureau does not host an official MCP server. Point the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) at `https://api.census.gov`, preloading popular tables (such as ACS5 `B01003` for total population) and geography parameters, or contribute an open-source adapter to this repository.

### llms.txt
> No `llms.txt` has been published.

### API access
```bash
GET https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=state:06&key={your_api_key}
```
- Request a free key at https://api.census.gov/data/key_signup.html.
- Combine the `for` and `in` parameters to target different geographies.

## Usage example
```
User: What is the current population of California use us-census
AI: The us-census query against 2023 ACS5 table B01003 reports California's total population is approximately ...
```

## Notes
- Some endpoints accept anonymous traffic, but registering a key increases the courtesy limit (about 1,000 requests per hour)—cache frequent queries to stay within quota.
- Responses are arrays of strings; convert them into structured objects before use.
- Never attempt to store personally identifiable information—Census datasets are already anonymized.

## License
Public Domain (U.S. federal government works).
