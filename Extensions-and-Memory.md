# Extensions and Long-Term Memory

[简体中文](Extensions-and-Memory-zh-CN) · [Home](Home)

GrayCode features an extensible ecosystem of plugins and agents, paired with a local-first dual memory architecture.

---

## 1. Extensibility & Agents

- **MCP (Model Context Protocol)**: Connect local `stdio` or remote `HTTP/SSE` MCP servers under **Settings → MCP** to introduce custom tools.
- **Skills System**: Load global or project-specific skills (`.graycode/skills`) on demand.
- **Sub-Agent Collaboration**: Dispatch concurrent foreground or background worker sub-tasks with isolated context and automatic result reporting.
- **ACP External Agents**: Integrate external coding agents (e.g., Kimi Code, Claude Code) under **Settings → Development → External Coding Agents** with fine-grained permission control.

---

## 2. Dual Memory Architecture

### Long-Term Fact Memory
- **Scoped Isolation**: Separate scopes for global preferences, project conventions, and character personas.
- **Semantic Recall**: Hybrid keyword and vector retrieval automatically recalls relevant facts during conversation.
- **Precise Revisions**: Supports fine-grained field-level updates and revision history.

### Workspace Working Memory
- **Engineering Conventions**: Models inspect repository architecture conventions using `memory_wake` and record decisions with `memory_note`.
- **Binary Tree Summarization**: Merges adjacent memory records into hierarchical summaries to prevent unbounded context growth.

---

## 3. Imported Memory Libraries

Import external knowledge graphs (e.g., LifeBook or Graphiti) into dedicated libraries, review them, and enable automatic recall for relevant conversations.
