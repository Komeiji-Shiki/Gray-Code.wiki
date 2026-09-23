# 模型与渠道配置

[English](Models-and-Channels) · [返回首页](Home)

在 **设置 → 渠道（Channels）** 中，你可以添加并管理所有大模型连接。每个渠道均可单独配置协议、接口地址、API Key、模型列表以及思考和视觉预处理参数。

---

## 1. 支持的协议类型

| 协议类型 | 常见服务商与场景 | 特性支持 |
| --- | --- | --- |
| **OpenAI Compatible** | DeepSeek、SiliconFlow、OneAPI、Ollama 等 | 标准 `tool_calls` 工具调用、兼容多模态传递 |
| **OpenAI Responses** | OpenAI 官方最新端点 | 官方最新输入块结构与多模态流式响应 |
| **Anthropic** | Claude 3.5 / 3.7 全系列 | 原生 Content Blocks、Thinking 思考模式、缓存优化 |
| **Gemini** | Google Gemini 1.5 / 2.0 / Flash | 原生多模态部件与 Function Calling |

---

## 2. 关键参数设置

- **API 地址与密钥**：根据服务商文档填写完整的 Base URL 和密钥。
- **思考模式（Reasoning / Thinking）**：针对 DeepSeek-R1、Claude 3.7 Sonnet 等推理模型开启思考支持，并可自定义思考 Token 预算。
- **多模态（Vision）**：开启后允许模型读取图片、截图与 PDF。
- **DeepSeek Vision 预处理**：针对 DeepSeek 视觉模型提供 PDF 逐页高精度栅格化、GIF 拆帧与图像尺寸自适应。

---

## 3. Prompt Caching（提示词缓存）支持

GrayCode 在协议层进行了优化，保证系统提示词、工具声明与历史上下文按稳定顺序组装。在使用 Claude、DeepSeek 等支持 Prompt Caching 的模型时，能够最大限度提升缓存命中率，大幅缩短响应时间并降低 API 成本。

---

## 4. 请求异常排查建议

1. **接口报错 401/403**：核对 API Key 是否正确，以及账户余额或配额是否充足。
2. **模型回复“看不到图片”**：检查渠道设置中是否开启了“多模态”开关，且所选模型确实支持视觉输入。
3. **工具调用解析失败**：若使用的第三方中转服务不完全兼容标准 Function Calling，可尝试在渠道设置中切换为 JSON/XML 工具模式。
