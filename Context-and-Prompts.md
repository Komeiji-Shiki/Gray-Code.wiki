# Context and Prompts Management

[简体中文](Context-and-Prompts-zh-CN) · [Home](Home)

GrayCode provides flexible prompt presets and dynamic context injection to keep model responses grounded in your project while managing token consumption.

---

## 1. Prompt Presets

Easily switch prompt presets above the chat input, or customize them under **Settings → Prompts**:

- **Code**: Full toolset enabled for software development and debugging.
- **Ask**: Read-only exploration mode with writing tools disabled.
- **Design**: Structured architectural proposals and technical designs.
- **Plan**: Task breakdown and TODO checklist generation.
- **Review**: Git diff inspection and code quality review.

---

## 2. Dynamic Workspace Context

On each turn, GrayCode can automatically inject relevant workspace status:
- **Directory Tree**: Project structure at a configured depth.
- **Active Editors**: List of currently open files and tabs.
- **Diagnostics**: LSP warnings and compile errors from open files.

Configure injection limits under **Settings → Context**.

---

## 3. Long Context Management

- **Incremental History Sync**: Low-latency updates without full historical re-serialization.
- **Automatic & Manual Summarization**: Condense earlier conversation turns when nearing context limits while preserving key decisions.
- **Prompt Preview**: Inspect the exact assembled prompt (system prompt, tool schemas, conversation history, and dynamic context) before sending.
