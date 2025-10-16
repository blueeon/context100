# OpenAlex

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.11-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
OpenAlex 是一个开放的学术知识图谱，涵盖论文、作者、机构、期刊与主题领域的关联关系，并提供类似 REST 的 API，便于检索引用链路与研究趋势。

## 数据来源
- 官方网站：https://openalex.org/
- 数据提供方：OurResearch (非营利组织)
- 最后更新：2024-11（每日增量更新）
- 数据包含：论文元数据、DOI、引用计数、学科分类、开源许可

## 为什么需要这个上下文
LLM 在学术引用时常无法验证文献是否真实存在或最新。OpenAlex API 提供 DOI 级别的结构化数据，使回答可附带确切出处并核验引用次数。

## 集成方式

### MCP集成（推荐）
> 官方尚未发布 OpenAlex 的现成 MCP 适配器。你可以使用 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.openalex.org` 生成自定义工具，并在 `config.yaml` 中预置常用筛选字段（如 `filter=concepts.id:C41008148` 对应人工智能）。也欢迎向本仓库提交开源适配器。 

### llms.txt
> OpenAlex 官网尚未发布 `llms.txt`，可在自建代理上维护。

### API调用
```bash
GET https://api.openalex.org/works?search={query}&filter=from_publication_date:2020-01-01
```
- 无需认证，但大规模调用需遵守 `User-Agent` 和限速规范。
- 返回 JSON，含分页与 `_rel` 链接，注意遍历。

## 使用示例
```
用户：列出 2023 年关于链式思维提示的顶级论文 use openalex
AI：openalex 查询到的 works 显示 "Chain-of-Thought Prompting Elicits Reasoning" 等论文，引用次数为...
```

## 注意事项
- API 采用 Cursor 分页，必要时增加 `cursor=*` 参数获取更多结果。
- 请在回答中注明引用年份与 DOI。
- 若需要全文，可结合开放获取链接（`open_access` 字段）。

## 许可证
OpenAlex 数据以 CC0 1.0 公有领域奉献发布。
