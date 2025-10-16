# Context100

> "100% trustworthy AI context"

Context100 is a curated collection of trustworthy context sources that you can plug into LLM-powered applications. By focusing on authority, freshness, and practical integration formats (MCP, `llms.txt`, and HTTP APIs), the project helps AI developers, researchers, and knowledge workers deliver grounded experiences.

## Quick start

1. Browse the [language-specific context directories](./contexts/) and pick an authoritative source that matches your use case.
2. Follow the integration snippet (MCP, `llms.txt`, or HTTP API) listed in each context profile.
3. Use the sample prompt in the profile to test the context with your chatbot.

## Directory

### English profiles (`./contexts/en/`)

#### Legal
- [US Federal Code (govinfo.gov)](./contexts/en/legal/us-federal-code.md)
- [Legislation.gov.uk](./contexts/en/legal/legislation-gov-uk.md)

#### Government data
- [World Bank Open Data](./contexts/en/government/world-bank-data.md)
- [US Census Bureau APIs](./contexts/en/government/us-census-bureau.md)

#### Academic resources
- [OpenAlex](./contexts/en/academic/openalex.md)
- [Crossref REST API](./contexts/en/academic/crossref.md)

#### Technical documentation
- [Context7 Code Documentation Service](./contexts/en/technical/context7.md)
- [Microsoft Learn Documentation MCP](./contexts/en/technical/microsoft-learn.md)
- [Stack Exchange Knowledge Base](./contexts/en/technical/stack-exchange.md)

#### General knowledge
- [Wikidata Query Service](./contexts/en/knowledge/wikidata.md)

#### Business intelligence
- [OpenCorporates](./contexts/en/business/opencorporates.md)

### 中文文档 (`./contexts/zh/`)

#### 法律法规
- [美国联邦法典（govinfo.gov）](./contexts/zh/legal/us-federal-code.md)
- [Legislation.gov.uk 英国法律数据库](./contexts/zh/legal/legislation-gov-uk.md)

#### 政府数据
- [世界银行开放数据](./contexts/zh/government/world-bank-data.md)
- [美国人口普查局 API](./contexts/zh/government/us-census-bureau.md)

#### 学术资源
- [OpenAlex 开放学术图谱](./contexts/zh/academic/openalex.md)
- [Crossref REST API](./contexts/zh/academic/crossref.md)

#### 技术文档
- [Context7 代码文档服务](./contexts/zh/technical/context7.md)
- [Microsoft Learn 官方文档 MCP](./contexts/zh/technical/microsoft-learn.md)
- [Stack Exchange 技术问答知识库](./contexts/zh/technical/stack-exchange.md)

#### 通用知识
- [Wikidata 查询服务](./contexts/zh/knowledge/wikidata.md)

#### 商业信息
- [OpenCorporates 全球企业注册信息](./contexts/zh/business/opencorporates.md)

## Contributing

We welcome verified, well-documented context sources. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and submit proposals using the [issue templates](./.github/ISSUE_TEMPLATE/).

## Standards

Every source in Context100 must satisfy the [collection standards](./STANDARDS.md) covering authority, accessibility, timeliness, utility, and technical feasibility.

## Related projects

- [Linkly AI](https://www.linkly.ai/)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [Anthropic `llms.txt` proposal](https://llmstxt.org/)

## License

Context100 is released under the [MIT License](./LICENSE).
