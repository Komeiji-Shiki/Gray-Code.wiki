# Models and Channels

[简体中文](Models-and-Channels-zh-CN) · [Home](Home)

Configure model providers under **Settings → Channels**. Each channel maintains its protocol, base URL, API key, model list, reasoning settings, and multimodal options.

---

## 1. Supported Protocols

| Protocol | Typical Providers & Scenarios | Highlights |
| --- | --- | --- |
| **OpenAI Compatible** | DeepSeek, SiliconFlow, OneAPI, Ollama, etc. | Standard `tool_calls`, compatible multimodal inputs |
| **OpenAI Responses** | OpenAI official latest endpoints | Latest input block structures and streaming |
| **Anthropic** | Claude 3.5 / 3.7 series | Native content blocks, thinking budget, cache optimization |
| **Gemini** | Google Gemini 1.5 / 2.0 / Flash | Native multimodal parts and function calling |

---

## 2. Key Settings

- **Base URL & API Key**: Fill in endpoint details provided by your service provider.
- **Reasoning / Thinking**: Enable reasoning support and configure thinking token budgets for models like DeepSeek-R1 or Claude 3.7 Sonnet.
- **Multimodal (Vision)**: Enable to allow sending screenshots, images, and PDFs.
- **DeepSeek Vision Preprocessing**: Dedicated PDF rasterization, GIF frame extraction, and image resizing for DeepSeek vision models.

---

## 3. Prompt Caching Optimization

GrayCode maintains deterministic prefix ordering across system instructions, tool declarations, and historical messages. When using providers that support prompt caching (such as Anthropic Claude or DeepSeek), this maximizes cache hit rates, significantly reducing latency and cost.

---

## 4. Troubleshooting

1. **401/403 Errors**: Verify your API key, endpoint base URL, and account quota.
2. **Model cannot see images**: Ensure the Multimodal toggle is enabled in the channel settings and the selected model supports vision.
3. **Tool calling errors**: If a third-party gateway does not fully adhere to the standard function calling format, try switching the channel's tool mode.
