# Tools and Workflows

[简体中文](Tools-and-Workflows-zh-CN) · [Home](Home)

GrayCode provides a comprehensive engineering toolchain covering file operations, diff inspection, terminal execution, Git worktrees, browser automation, and computer control.

---

## 1. Code Search and Safe Editing

- **Precise Search**: `search_in_files` (global text/regex search) and `read_file` (ranged reading) work alongside LSP services (definitions, references) to locate code accurately.
- **Diff Review**: Code modifications produce visual diff cards highlighting additions and deletions, requiring user confirmation before writing to disk.
- **Batch Editing**: Plan and modify multiple independent files safely in a single turn.

---

## 2. Integrated Terminal & Shell Support

- **Command Execution**: The assistant runs builds, tests, package managers, and scripts via `execute_command`.
- **Approval Policies**: Dangerous operations such as file deletions or system changes trigger confirmation cards.
- **Multiple Shells**: Native support for PowerShell, CMD, Git Bash, and WSL on Windows.

---

## 3. Git Worktrees for Parallel Workflows

- **Isolated Branch Environments**: Use Git Worktrees to create separate physical checkouts.
- **Concurrent Task Execution**: Work on multiple tasks or bug fixes simultaneously without branch-switching conflicts.

---

## 4. Browser & Computer Automation

- **Built-in Browser (Browser Use)**: Browse documentation, scrape data, fill forms, or preview web applications using coordinate clicks or DOM references.
- **Windows Computer Control (Computer Use)**: Observe and interact with desktop applications via screen capture and Windows UI Automation, with automatic pause on manual user takeover.
