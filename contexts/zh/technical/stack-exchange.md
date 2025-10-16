# Stack Exchange Knowledge Base

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.10-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
Stack Exchange API 暴露了 Stack Overflow、Server Fault、Super User 等技术问答社区的结构化数据，可用于检索已验证的解决方案与代码片段。

## 数据来源
- 官方网站：https://api.stackexchange.com/
- 数据提供方：Stack Exchange, Inc.
- 最后更新：2024-10（持续更新）
- 数据包含：问题、答案、投票、标签、用户信誉等元数据

## 为什么需要这个上下文
LLM 在回答编程问题时可能引用错误示例或忽略最佳实践。Stack Exchange 的高票答案能提供社区验证的解决方案，帮助模型生成更可靠的技术回答。

## 集成方式

### MCP集成（推荐）
> Stack Exchange 官方尚未提供 MCP 包。你可以使用 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.stackexchange.com/2.3`，并在 `operations` 中封装常用标签、排序方式及 Markdown 化的回答摘要。欢迎在本仓库分享经过验证的适配器。

### llms.txt
> 官方暂未提供 `llms.txt`。

### API调用
```bash
GET https://api.stackexchange.com/2.3/search/advanced?order=desc&sort=votes&tagged={tag}&site=stackoverflow
```
- 未认证访问有配额限制；使用 `key` 参数可提高每日请求量。
- 响应默认为 gzip 压缩 JSON，确保客户端支持解压。

## 使用示例
```
用户：查找 Python 数据类的最佳实践 use stack-exchange
AI：stack-exchange 返回的高票答案建议使用 `dataclasses` 模块，并附示例代码...
```

## 注意事项
- 回答可能受版权 (CC BY-SA 4.0) 限制，引用时需注明作者及链接。
- 请遵守 Stack Exchange API 每秒 30 次的配额限制。
- 过滤掉过旧的答案，可结合 `fromdate` 参数限制时间范围。

## 许可证
内容依照 Creative Commons Attribution-ShareAlike 4.0 发布；API 使用遵守 Stack Exchange Terms of Service。
