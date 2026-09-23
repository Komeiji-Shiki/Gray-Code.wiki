# Getting Started (Windows Desktop)

[简体中文](Getting-Started-zh-CN) · [Home](Home)

---

## 1. Download and Installation

Download the latest release from [GitHub Releases](https://github.com/Komeiji-Shiki/Gray-Code/releases):
- **Installer edition**: Run `GrayCode-win-x64-Setup.exe`. It creates desktop shortcuts and supports automatic updates.
- **Portable edition**: Extract the ZIP package and run `GrayCode.exe`. It can be run from any folder or USB drive.

> Note: GrayCode 2.0 is a standalone desktop application and does not require VS Code.

---

## 2. Configure Your First Model Provider

1. Open **Settings** at the bottom-left and select **Channels**.
2. Click **Add Channel** and select your API type:
   - **OpenAI Compatible**: For DeepSeek, SiliconFlow, OneAPI, Ollama, and other OpenAI-compatible endpoints.
   - **OpenAI Responses**: For official OpenAI Responses endpoints.
   - **Anthropic**: For Claude official APIs and proxies.
   - **Gemini**: For Google Gemini APIs.
3. Fill in your Base URL, API Key, and Model ID (as specified in your provider's documentation).
4. Save the channel, return to the chat view, and select your configured channel and model below the input box.

---

## 3. Run Your First Coding Task

1. Open or select a local workspace directory in the top/left workspace selector.
2. Ensure the prompt preset is set to **Code**.
3. Type your request, for example:
   > Read the project structure, explain the main components, and suggest improvements.
4. The assistant will search and read relevant files. When proposing code edits, it displays native diff cards for your review before applying changes.

---

## 4. Workbench Layout

- **Sidebar**: Manage conversations, project tasks, branch histories, and drafts.
- **Workbench**: Access file navigation, diff inspection, terminals, Git tools, built-in browser, and computer automation.
- **Modes**: Switch between **Chat**, **Code**, and **Character** workflows from the top-left menu.
