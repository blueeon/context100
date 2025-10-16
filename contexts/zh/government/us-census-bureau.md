# US Census Bureau APIs

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.07-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
美国人口普查局提供数十个公开 API，覆盖人口统计、经济普查、社区调查 (ACS) 等权威数据，广泛应用于公共政策和商业选址分析。

## 数据来源
- 官方网站：https://www.census.gov/data/developers.html
- 数据提供方：U.S. Census Bureau
- 最后更新：2024-07（ACS 5-year 2023 数据发布）
- 数据包含：人口、住房、经济、地理区划、社区调查估计值

## 为什么需要这个上下文
LLM 容易在美国人口统计问题上给出过时或不精确的数字。Census API 提供细粒度的地理层级和最新估计，可为政策简报或商业规划提供可信依据。

## 集成方式

### MCP集成（推荐）
> 普查局暂未提供官方 MCP 服务器。你可以基于 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.census.gov`，在自定义配置中预置常用数据表（如 ACS5 `B01003` 总人口）和地理参数，或提交开源适配器到本仓库。

### llms.txt
> 官方未提供 `llms.txt`。

### API调用
```bash
GET https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=state:06&key={your_api_key}
```
- 在 https://api.census.gov/data/key_signup.html 注册免费密钥。
- `for` 和 `in` 参数可组合不同地理层级。

## 使用示例
```
用户：加州当前人口是多少 use us-census
AI：us-census 返回的 2023 ACS5 表 B01003 显示加州总人口约为...
```

## 注意事项
- 某些 API 支持未认证访问，但申请密钥可将礼貌限速提高到约每小时 1,000 次，并建议缓存常用查询。
- 响应格式为数组字符串，解析时需转换为结构化对象。
- 切勿在应用中存储个人可识别信息；普查数据已做匿名化处理。

## 许可证
Public Domain（美国联邦政府作品）。
