# Crossref REST API

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.09-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
Crossref REST API 提供全球期刊、会议论文、书籍与预印本的 DOI 元数据，是学术引用链条的核心基础设施。

## 数据来源
- 官方网站：https://www.crossref.org/services/metadata-delivery/rest-api/
- 数据提供方：Crossref (DOI 注册机构)
- 最后更新：2024-09（持续滚动更新）
- 数据包含：DOI、标题、作者、期刊信息、引用计数、参考文献列表

## 为什么需要这个上下文
LLM 容易捏造 DOI 或引用不存在的文章。Crossref API 可即时校验 DOI 与元数据，使回答附带真实、可解析的引用链接。

## 集成方式

### MCP集成（推荐）
> 当前没有官方 Crossref MCP 适配器。建议使用 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.crossref.org`，并在自定义工具中封装 DOI 校验或引用格式化逻辑。如需托管公共 MCP 服务，请先阅读 Crossref 的 API 使用政策。

### llms.txt
> Crossref 尚未发布 `llms.txt`，鼓励社区贡献。

### API调用
```bash
GET https://api.crossref.org/works?query={keywords}&mailto={contact_email}
```
- 建议添加 `mailto` 参数，便于 Crossref 识别调用方。
- 可使用 `filter=from-pub-date:2023-01-01` 等筛选器限制范围。

## 使用示例
```
用户：查找 2022 年关于 Diffusion 模型的综述论文 use crossref
AI：crossref 返回的结果中包含 DOI 10.1109/TPAMI.2022.xxxxx 的综述，刊载于...
```

## 注意事项
- API 默认分页 20 条，使用 `rows` 调整数量。
- 引用计数为 Crossref 内部统计，可能与 Google Scholar 等平台不同。
- 遵循 Crossref 的礼貌使用政策，避免每秒超过 50 次请求。

## 许可证
Crossref 元数据以 CC0 1.0 公有领域奉献发布。
