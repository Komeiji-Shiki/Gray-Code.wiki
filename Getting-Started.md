# Getting Started: Windows Desktop

[简体中文](Getting-Started-zh-CN) · [Home](Home)

## Install

Download GrayCode 2.0.0-pre.3 from [Releases](https://github.com/Komeiji-Shiki/Gray-Code/releases/tag/v2.0.0-pre.3). For Windows x64, run GrayCode-win-x64-Setup.exe or extract the entire portable ZIP and launch GrayCode.exe inside GrayCode-win32-x64. Keep the portable directory intact. The release includes SHA256SUMS.txt for checking downloads.

The desktop application does not require VS Code. Linux and macOS desktop packages have not been released and verified. For the older extension, see the [1.x legacy page](VS-Code-1.x-Legacy).

## Connect a model

1. Open Settings at the bottom of the left sidebar and create a channel.
2. Choose Gemini, OpenAI Compatible, OpenAI Responses, or Anthropic according to the API you actually use.
3. Enter the provider's URL, API key, and model ID; save your settings.
4. On the chat screen, select a channel, model, and prompt preset below the input, then send a message.

The model API key is a provider credential. It is separate from Account and Authorization, which controls Web and bot users. [Models and Channels](Models-and-Channels) explains provider options and troubleshooting.

## Conversations and projects

The top-left menu switches between Chat, Code, and Character. Switching modes keeps the current conversation; New Conversation creates a new one. A new ordinary chat gets its own workspace rather than inheriting the last Code project's directory.

To edit an existing project, switch to Code, select or add its folder in the workspace selector, and create a conversation under that project. The workbench offers files, editor, terminal, Git, diff, and browser panels. Project and file menus include Windows File Explorer actions. You can drag sidebar items to change their display order without changing project membership.

Attach relevant files or images to a message when needed. Review file changes in the diff panel before accepting them.

## Updates and moving computers

The installed edition offers update controls in Settings. Offline updates need the matching package and update manifest. For a portable update, save your work, fully exit the app, replace program files, and keep portable-data. Moving local conversations or project sources to another computer requires separate backups; see [Settings, Storage, and Sync](Settings-Storage-and-Sync).
