# World Bank Open Data

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.10-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
世界银行开放数据平台提供全球经济、社会、环境等指标的历史序列，覆盖 200 多个国家和地区，适合宏观分析、可持续发展监测以及 ESG 报告生成。

## 数据来源
- 官方网站：https://data.worldbank.org/
- 数据提供方：The World Bank Group
- 最后更新：2024-10（指标每月滚动更新）
- 数据包含：GDP、人口、教育、气候、发展目标等指标及元数据

## 为什么需要这个上下文
LLM 在回答宏观经济问题时容易使用过时数据或缺乏国家级细分指标。World Bank API 提供实时更新的统计数据，使回答可追溯、可验证。

## 集成方式

### MCP集成（推荐）
> 世界银行未提供官方 MCP 包。可参考 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.worldbank.org/v2`，并在配置中封装常用指标查询、分页解析与单位换算，供 Claude、ChatGPT 等客户端调用。

### llms.txt
> 世界银行暂未公开 `llms.txt`。可在组织内自行托管并同步更新。

### API调用
```bash
GET https://api.worldbank.org/v2/country/{country}/indicator/{series}?format=json&per_page=100
```
- 无需认证，但须遵守 1,000 次/小时的礼貌限制。
- `format=xml` 亦受支持，适合 XML 解析器。

## 使用示例
```
用户：获取印度最近五年的 GDP 常值 use world-bank
AI：根据 world-bank 指标 NY.GDP.MKTP.KD，印度 2019-2023 年的 GDP（2015 年不变价）依次为...
```

## 注意事项
- 某些指标存在修订延迟，需在回答中注明数据年份。
- 建议缓存热门指标，减少重复请求。
- MCP/Agent 在解析 JSON 时需注意响应的分页结构（数组第 0 项为元数据）。

## 许可证
Creative Commons Attribution 4.0 (CC BY 4.0)。
