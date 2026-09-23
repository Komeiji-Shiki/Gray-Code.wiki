# 快速开始：Windows 桌面版

[English](Getting-Started) · [返回首页](Home)

---

## 1. 下载与安装

从 [GitHub Releases](https://github.com/Komeiji-Shiki/Gray-Code/releases) 下载最新发行版：
- **安装版**：运行 `GrayCode-win-x64-Setup.exe`，安装后自动创建桌面快捷方式，支持自动更新。
- **便携版（Portable）**：解压压缩包后，直接运行其中的 `GrayCode.exe` 即可使用。便携版可随意移动目录或放在 U 盘中随身携带。

> 提示：GrayCode 2.0 是独立的桌面应用程序，无需安装 VS Code。

---

## 2. 配置第一个模型渠道

1. 打开应用左下角的 **设置（Settings）**，进入 **渠道（Channels）** 页面。
2. 点击 **添加渠道**，选择你的 API 服务类型：
   - **OpenAI Compatible**：适配 DeepSeek、SiliconFlow、OneAPI、Ollama 等兼容 OpenAI 的服务。
   - **OpenAI Responses**：适配 OpenAI 官方 Responses 接口。
   - **Anthropic**：适配 Claude 官方接口或中转。
   - **Gemini**：适配 Google Gemini 官方接口。
3. 填入你的 API 地址（Base URL）、API Key 与模型名称（如 `deepseek-chat`、`claude-3-7-sonnet` 等）。
4. 保存渠道配置后，回到聊天界面。在输入框下方选择刚刚添加的渠道与模型，即可开始发送消息。

---

## 3. 进行第一次编程任务

1. 在顶部或左侧工作区管理器中点击 **选择项目**，打开你要操作的本地代码库。
2. 将输入框上方的模式切换为 **Code**。
3. 发送你的需求，例如：
   > 请阅读当前项目的代码结构，帮我分析一下核心模块并给出一个优化建议。
4. 模型会自动使用文件读取和搜索工具分析项目，并为你提供详尽分析。如需修改文件，系统会在修改前展示 Diff 审阅卡片供你确认。

---

## 4. 界面与功能布局

- **左侧边栏**：管理普通对话、项目任务、分支历史与草稿。
- **右侧工作台**：按需打开文件浏览器、差异对比（Diff）、终端、Git 面板、内置浏览器以及电脑操作面板。
- **模式切换**：左上角可在 **对话**、**代码** 和 **角色** 场景间自由切换。
