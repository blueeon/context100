# Context7 代码文档服务

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.12-blue)]()
[![Integration](https://img.shields.io/badge/integration-MCP-purple)]()

## 简介
Context7 由 Upstash 推出，提供涵盖热门前端、后端与云服务库的最新官方文档、代码片段与最佳实践。借助其远程 MCP 服务器，LLM 可以在回答时实时检索版本化的 API 说明与工作示例，避免引用过时资料。

## 数据来源
- 官方网站：https://context7.com/
- 数据提供方：Upstash, Inc.
- 最后更新：2024-12（npm 包 `@upstash/context7-mcp` 持续发布）
- 数据包含：开源项目的 API 参考、配置向导、常见问题与经维护的代码范例

## 为什么需要这个上下文
常见的代码助手往往引用训练数据中的旧版本接口，导致指令或 SDK 用法错误。Context7 每日同步官方文档与范例，能在提示中注入当前版本的 API 签名与完整代码，显著降低“幻觉”与兼容性问题。

## 集成方式

### MCP集成（推荐）
```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```
- 远程端点默认无需 API Key；若需更高频率，可在 `headers` 中追加 `CONTEXT7_API_KEY`。
- 也可通过 `npx -y @upstash/context7-mcp` 在本地以 stdio 方式运行。

<summary><b>Install In Claude</b></summary>
```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```
<summary><b>Install In ChatGPT</b></summary>
在 ChatGPT 浏览器端打开 **Settings → Connectors → Create custom connector**，命名为 `Context7`，URL 填写 `https://mcp.context7.com/mcp`，认证保持 `No authentication`。

### llms.txt
> 官方暂未发布 `llms.txt`。

### API调用
> Context7 未提供无需请求头的公开 GET API，请通过 MCP 工具调用。

## 使用示例
```
用户：生成兼容 Next.js 15 的 edge 中间件，记得 use context7
AI：根据 context7 的 Next.js 文档，需在 middleware.ts 中调用 `NextResponse.rewrite` 并检查 cookies...
```

## 注意事项
- 免费匿名访问存在速率限制，需大量请求时建议申请 Context7 API Key。
- 返回内容可能包含 Markdown 元素与代码块，注意在回答中保留原有格式。
- 某些企业或私有仓库条目需关联的 GitHub 账号授权后才可检索。

## 许可证
Context7 MCP 服务以 MIT 许可开源，底层文档遵循各项目原始授权条款。
