# FAQ

[简体中文](FAQ-zh-CN) · [Home](Home)

## Does the 2.0 desktop edition require VS Code?

No. Windows x64 users can run the Setup installer or extract the entire portable ZIP and start GrayCode.exe. The older extension has a separate [legacy page](VS-Code-1.x-Legacy).

## What moves with a portable USB drive?

Configuration and its key in portable-data move with the program. Imported memory libraries explicitly placed under memory-storage synchronize as well. Ordinary chat history, ordinary memory, project source files, checkpoints, and account authorization need separate migration. See [Storage](Settings-Storage-and-Sync).

## Why did an ordinary chat use a Code project?

New ordinary chats in 2.0.0-pre.3 create dedicated workspaces. Existing conversations retain their original workspace. To edit a particular project, choose it in Code mode.

## How can I open a file or workspace in File Explorer?

On desktop, use the file tree's menu to reveal a file; folder, project, and linked workspace menus provide folder-opening actions. The Web version accesses files on the host computer, not the browser user's local File Explorer.

## Is a model API key the same as Account and Authorization?

No. The API key connects to a model provider. Account and Authorization controls identity, tool access, and workspace permissions for Web and bot users.

## Where should I start when something fails?

For a model request, check the endpoint, key, model ID, network, and quota. For tools, also inspect tool toggles, preset policy, and approvals. For an update, verify the package and manifest match and the app has fully exited. Report reproducible steps and errors in [Issues](https://github.com/Komeiji-Shiki/Gray-Code/issues) without including credentials.
