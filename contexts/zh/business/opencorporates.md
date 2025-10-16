# OpenCorporates

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.08-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
OpenCorporates 聚合 200+ 国家和地区的公司注册信息，提供 REST API 查询企业登记、董事、高级管理人员及备案历史。

## 数据来源
- 官方网站：https://opencorporates.com/
- 数据提供方：OpenCorporates Ltd.
- 最后更新：2024-08（每日同步官方公司登记处）
- 数据包含：公司名称、注册号、注册地址、状态、官员名单、备案文件链接

## 为什么需要这个上下文
LLM 在商业尽调场景中可能提供错误或过期的企业信息。OpenCorporates 的结构化数据帮助验证企业存在性、状态与关键人员，降低误报风险。

## 集成方式

### MCP集成（推荐）
> OpenCorporates 未提供官方 MCP 包。可借助 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.opencorporates.com/v0.4`，在配置中封装企业搜索、司法辖区过滤和风险标签等常用操作。通过 PR 分享配置可以帮助他人复用。

### llms.txt
> 官方未提供 `llms.txt`。

### API调用
```bash
GET https://api.opencorporates.com/v0.4/companies/search?q={company_name}&api_token={token}
```
- 在 https://api.opencorporates.com/documentation/API-Reference 注册账号并获取 token。
- 免费计划有限流量（每月 2,000 次调用）。

## 使用示例
```
用户：查询 OpenAI 的注册信息 use opencorporates
AI：opencorporates 返回的记录显示 OpenAI, LLC 注册于美国特拉华州，状态为 Active，注册号为...
```

## 注意事项
- 某些司法辖区数据受授权协议限制，必要时需升级付费计划。
- 返回数据为 JSON，注意分页 (`page` 参数) 和结果排序。
- 在公开回答中遵守当地数据保护法规，避免滥用个人信息。

## 许可证
开放数据受 Open Database License (ODbL) 约束，API 使用遵循 OpenCorporates 服务条款。
