# Legislation.gov.uk

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.08-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
英国国家档案馆维护的 Legislation.gov.uk 提供英国议会通过的成文法、次级立法以及修订历史，可用于合规审查和比较法研究。

## 数据来源
- 官方网站：https://www.legislation.gov.uk/
- 数据提供方：The National Archives (UK)
- 最后更新：2024-08
- 数据包含：现行/历史法律文本、修订标记、PDF/HTML/XML 下载

## 为什么需要这个上下文
LLM 在处理跨司法辖区法规时容易混淆现行条款与历史版本。Legislation.gov.uk 的官方 XML/JSON 元数据允许开发者明确指定修订状态，从而减少法律误用。

## 集成方式

### MCP集成（推荐）
> 目前没有官方的 Legislation.gov.uk MCP 适配器。可以通过 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://www.legislation.gov.uk` 的 JSON/XML 端点，自行定义检索命令和参数，并在 PR 中分享验证步骤，帮助他人快速复用。

### llms.txt
> 官方未提供 `llms.txt`。如需静态声明，请在自己的域名下托管并在 PR 中注明。

### API调用
```bash
GET https://www.legislation.gov.uk/ukpga/{year}/{chapter}/data.json
```
- 也可通过 `data.xml` 或 `primary.xml` 访问结构化内容。
- 无需认证，但遵循合理的请求频率（建议 >1 秒/请求）。

## 使用示例
```
用户：对比英国 2010 年平等法案第19条的原文 use legislation-uk
AI：legislation-uk 返回的 JSON 显示第19条定义“间接歧视”，具体为...
```

## 注意事项
- 某些历史文档只提供 PDF，需要额外 OCR 处理。
- 数据使用需遵循英国国家档案馆的 Open Government Licence (OGL)。
- 确保在对话中提示法律仅供参考，并建议用户寻求专业律师意见。

## 许可证
Open Government Licence v3.0。
