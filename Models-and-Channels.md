# Models and Channels

[简体中文](Models-and-Channels-zh-CN) · [Home](Home)

Settings → Channels stores each model connection: API type, endpoint, key, model list, streaming, retry, and context options. Choose the active channel and model below the chat input.

| Type | Intended API |
| --- | --- |
| Gemini | Google Gemini API and compatible services |
| OpenAI Compatible | Chat Completions compatible providers, gateways, and local servers |
| OpenAI Responses | Responses style endpoints |
| Anthropic | Claude API |

Use the endpoint and model ID documented by your actual provider or gateway. Enter API keys only in channel settings, never in project files, public issues, or messages to the model. Portable settings include provider configuration and a companion decryption key, so protect a portable drive that contains them.

## Tool calls and parameters

Prefer the provider's native tool-calling format. If a compatible gateway does not support it correctly, inspect the channel's XML or JSON tool mode. A tool also depends on Settings → Tools, the prompt preset, and execution or approval policies.

Sampling, output limits, reasoning settings, headers, and custom request fields depend on the selected provider and model. Local token counting is an estimate; remote counting can send another request. Actual charges are determined by the provider. Image, PDF, and screenshot handling depends on model and endpoint support.

## Troubleshooting

Check the URL, key, model ID, network, and quota first. If text works but tools fail, inspect the tool-call format. If failures appear only with long history or attachments, check context limits, formats, and summarization. Run details display errors.

[Context and Prompts](Context-and-Prompts) · [FAQ](FAQ)
