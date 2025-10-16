# Wikidata Query Service

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.10-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## Overview
Wikidata is the Wikimedia Foundation's open knowledge graph. The Wikidata Query Service (WDQS) offers a SPARQL endpoint for retrieving structured entities and relationships.

## Data sources
- Official website: https://www.wikidata.org/
- Provider: Wikimedia Foundation
- Last updated: 2024-10 (near-real-time sync with other Wikimedia projects)
- Data coverage: Entities such as people, places, organizations, and scientific concepts, with properties and cited references

## Why this context matters
LLMs often answer factual questions without traceable evidence. Wikidata's verifiable references and structured attributes allow responses to include inspectable provenance.

## Integration

### MCP integration (recommended)
> The Wikidata community has not released an official MCP adapter. Point the [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) at `https://query.wikidata.org`, and preload common SPARQL templates to simplify prompts. If you build a reusable adapter, please contribute it via PR.

### llms.txt
> Wikidata does not publish an `llms.txt`; organizations can host their own mirrors if required.

### API access
```bash
GET https://query.wikidata.org/sparql?format=json&query=SELECT%20?item%20?itemLabel%20WHERE%20{?item%20wdt:P31%20wd:Q146.}
```
- URL-encode SPARQL statements in requests.
- Respect the courtesy limit of roughly one request per second and include a descriptive `User-Agent`.

## Usage example
```
User: List all cat breeds use wikidata
AI: The wikidata SPARQL query returns entities such as British Shorthair (Q666988) and Siamese cat (Q25574) along with labels ...
```

## Notes
- WDQS enforces timeouts (about 60 seconds); optimize or split complex queries.
- The knowledge graph is community-maintained—cite sources and flag potential inconsistencies.
- Heavy usage should rely on mirrors or Wikimedia Cloud Services deployments.

## License
Creative Commons CC0 1.0 public domain dedication.
