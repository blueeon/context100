# Microsoft Learn 官方文档 MCP

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.11-blue)]()
[![Integration](https://img.shields.io/badge/integration-MCP-purple)]()

## 简介
Microsoft Learn MCP Server 向 LLM 暴露 Azure、.NET、Dynamics 365 等产品的官方技术文档、代码示例与操作指南，支持语义检索与全文抓取工具，确保回答内容与微软发布保持同步。

## 数据来源
- 官方网站：https://learn.microsoft.com/
- 数据提供方：Microsoft
- 最后更新：2024-11（公共预览版本持续更新）
- 数据包含：Microsoft Learn 文章、API 参考、CLI 命令、官方代码示例

## 为什么需要这个上下文
微软技术栈更新频繁，LLM 容易引用过时的 CLI 语法或 SDK API。通过 Microsoft Learn MCP，AI 助手可直接搜索、抓取最新的官方文档和代码片段，用于验证实现步骤或补充权威引用。

## 集成方式

### MCP集成（推荐）
```json
{
  "mcpServers": {
    "microsoft.docs.mcp": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```
- 远程端点基于 Streamable HTTP，兼容 VS Code GitHub Copilot、Claude、Cursor 等客户端。
- 如需代理旧版客户端，可使用 `npx -y mcp-remote https://learn.microsoft.com/api/mcp` 启动本地桥接。

<summary><b>Install In Claude</b></summary>
```bash
claude mcp add --transport http microsoft_docs_mcp https://learn.microsoft.com/api/mcp
```
<summary><b>Install In ChatGPT</b></summary>
在 ChatGPT 浏览器端开启 **Settings → Connectors → Developer mode**，点击 **Create**，命名为 `Microsoft Learn`，URL 输入 `https://learn.microsoft.com/api/mcp`，认证设为 `No authentication` 并信任该应用。

### llms.txt
> Microsoft Learn 未公开 `llms.txt` 文件。

### API调用
> 官方未提供无需自定义头部的 RESTful GET 接口；请使用 MCP 工具 `microsoft_docs_search` 与 `microsoft_docs_fetch`。

## 使用示例
```
用户：请根据官方文档写出 Azure Container Apps 启动托管身份的 CLI 步骤，use microsoft.docs.mcp
AI：microsoft.docs.mcp 返回的 Learn 文章指出需依次执行 `az containerapp env create` 与 `az containerapp identity assign`...
```

## 注意事项
- 该服务处于 Public Preview，工具列表可能随时调整，客户端需动态刷新 `tools/list`。
- 若遇到 HTTP 405，说明以浏览器直接访问端点；请通过 MCP 客户端连接。
- 搜索结果以 Markdown 返回，可直接嵌入回答，注意引用原始链接。

## 许可证
内容遵循 Microsoft Learn 使用条款；MCP 服务器依照仓库中的 MIT 许可证发布。
