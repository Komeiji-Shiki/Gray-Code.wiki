# Tools and Workflows

[简体中文](Tools-and-Workflows-zh-CN) · [Home](Home)

## Projects and file review

In Code mode, choose the project directory before creating a project conversation. The workbench's Files panel can browse, create, rename, move, and remove files in that workspace. Menus for a project or file can open its folder or reveal the file in Windows File Explorer. A Web session works on the server computer; its browser cannot open the viewer's local File Explorer.

The assistant can read, search, and change files; use terminal commands, language services, Git, debugging, browser, and computer tools. File writes can be reviewed in the diff panel. Settings and authorization determine which actions require approval. Review the actual diff and test results before accepting broad changes.

## A practical workflow

1. Understand a project: have the assistant search entry points and explain the relevant call path with evidence.
2. Implement: use a Design or Plan preset for constraints, then Code for edits and focused checks.
3. Review: inspect the diff, Git state, and run record, and ask for corrections where needed.
4. Continue longer work: use TODOs, checkpoints, and background tasks. Back up project sources with Git or another method.

The built-in browser can keep its page session. Windows computer tools can observe and operate desktop applications. Actual authorization still applies to account actions and external messages. MCP, Skills, Sub-Agents, and ACP expand available tools; see [Extensions and Memory](Extensions-and-Memory).

## A missing tool or file

Check the active workspace, model channel, prompt preset, tool toggle, and approval policy. File tools are bounded by the authorized workspace. To edit an existing project from an ordinary chat, switch to Code and select that project.
