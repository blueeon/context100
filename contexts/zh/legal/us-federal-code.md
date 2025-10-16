# US Federal Code (govinfo.gov)

[![Status](https://img.shields.io/badge/status-active-green)]()
[![Updated](https://img.shields.io/badge/updated-2024.09-blue)]()
[![Integration](https://img.shields.io/badge/integration-API-blue)]()

## 简介
美国政府出版局（GPO）通过 govinfo.gov 提供《美国法典》(United States Code) 的权威数字版本。API 允许检索章节、条款及修订历史，适合构建法律问答或法规合规助手。

## 数据来源
- 官方网站：https://www.govinfo.gov/
- 数据提供方：U.S. Government Publishing Office
- 最后更新：2024-09（法典最新发布批次）
- 数据包含：美国法典的标题、章节、修订记录、PDF/HTML 正文链接

## 为什么需要这个上下文
LLM 往往难以准确引用最新的联邦法律条款，尤其在法规频繁更新或措辞细致的情境下。govinfo 的权威文本和修订记录可以为法律助手提供准确上下文，降低引用错误风险。

## 集成方式

### MCP集成（推荐）
> govinfo 目前没有官方 MCP 工具。可以借助 [Model Context Protocol OpenAPI server](https://github.com/modelcontextprotocol/servers/tree/main/openapi) 指向 `https://api.govinfo.gov`，并在配置文件中加入常用标题/章节的快捷命令。若你已验证自建适配器可用，欢迎在 Pull Request 中附带安装步骤。

### llms.txt
> 官方尚未提供 `llms.txt`，如需该格式请自建镜像并在此处记录 URL。

### API调用
```bash
GET https://api.govinfo.gov/uscode/{title}?api_key={your_api_key}&format=json
```
- API Key 可在 https://api.data.gov/signup/ 申请（govinfo 使用 data.gov 的统一密钥）。
- 响应包含章节元数据及可下载链接，可在聊天机器人中按需展开。

## 使用示例
```
用户：请引用美国法典第26编第61条的定义 use govinfo-usc
AI：根据 govinfo-usc API 返回的最新文本，第26编第61条定义了“总收入”，其核心内容为...
```

## 注意事项
- 建议申请 data.gov API Key，将礼貌限速提升至约每小时 1,000 次，并缓存常用条款以控制配额。
- 某些章节仅提供 PDF，需要预先准备 OCR 或 HTML 转换流程。
- 留意 `supplement` 字段区分主版本与累积更新。
- 在回答中加入免责声明，提醒用户咨询专业律师获取正式意见。

## 许可证
公共领域（美国政府作品）。
