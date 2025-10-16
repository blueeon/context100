# Context100 Collection Standards

1. **Authority**
   - Sources must originate from official institutions, recognized research organizations, or widely trusted open-data publishers.
   - Documentation should cite the primary steward or owner of the dataset or service.

2. **Accessibility**
   - Data must be publicly accessible without violating copyright or licensing terms.
   - Preferred sources provide documented HTTP APIs, MCP packages, or `llms.txt` endpoints for straightforward integration.

3. **Freshness**
   - Dynamic datasets should refresh at least every six months.
   - Static or historical collections are acceptable if the provenance is clear and versioning is documented.

4. **Utility**
   - Each context must serve a well-defined audience (e.g., legal professionals, academic researchers, technical teams).
   - Documentation should describe the LLM limitations the context mitigates and offer a prompt-level example.

5. **Technical feasibility**
   - Integration must be viable via MCP, `llms.txt`, or HTTP GET requests with machine-readable responses (JSON, XML, CSV, etc.).
   - Authentication requirements, rate limits, and usage constraints must be spelled out so implementers can design resilient agents.
