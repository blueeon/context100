# Wikidata Query Service

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.10-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
Wikidata 是维基媒体基金会维护的开放知识图谱，Wikidata Query Service (WDQS) 提供 SPARQL 接口，可检索结构化实体及其关系。

## 数据来源
- 官方网站：https://www.wikidata.org/
- 数据提供方：Wikimedia Foundation
- 最后更新：2024-10（实时同步维基百科等项目）
- 数据包含：人物、地点、组织、科学概念等实体及属性、引用来源

## 为什么需要这个上下文
LLM 在回答事实性问题时容易给出无出处的陈述。Wikidata 的可验证引用与结构化属性可为回答提供可追踪的证据链。

## 集成方式

### MCP集成（推荐）
> Wikidata 社区暂未发布官方 MCP 适配器。可以采用 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://query.wikidata.org`，并在配置中预置常见 SPARQL 模板以降低 Prompt 复杂度。若你完成了通用适配器，欢迎提交 PR。

### llms.txt
> Wikidata 未提供 `llms.txt`；可在代理或缓存层自建。

### API调用
```bash
GET https://query.wikidata.org/sparql?format=json&query=SELECT%20?item%20?itemLabel%20WHERE%20{?item%20wdt:P31%20wd:Q146.}
```
- 默认需要 URL 编码 SPARQL 语句。
- 遵守每秒 1 次请求的礼貌限制，可使用 `User-Agent` 标识应用。

## 使用示例
```
用户：列出所有猫的品种实体 use wikidata
AI：wikidata 返回的 SPARQL 结果包含英国短毛猫(Q666988)、暹罗猫(Q25574) 等实体，并附带标签...
```

## 注意事项
- WDQS 有查询超时（默认 60 秒）；复杂查询需优化或拆分。
- 数据由社区维护，请在回答中注明来源并提醒可能存在偏差。
- 大规模使用建议自建镜像或利用 Wikimedia Cloud 服务。

## 许可证
Creative Commons CC0 1.0 公有领域奉献。
