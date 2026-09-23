# Settings, Storage, and Data Sync

[简体中文](Settings-Storage-and-Sync-zh-CN) · [Home](Home)

GrayCode operates on a **Local-First** architecture. All configurations, conversation records, and memories are stored locally on your machine.

---

## 1. Data Storage Architecture

- **Application Data**: Located at `%APPDATA%\GrayCode\platform-data` by default, managing SQLite databases, conversation history, workspace bindings, and memory. Source code remains in your local project directories.
- **Custom Data Directory**: Pass `--data <path>` to specify a dedicated data directory for multi-instance or isolated testing.
- **Portable Edition (`portable-data`)**: Portable packages store encrypted channel settings, prompts, MCP configurations, and themes inside `portable-data`, ready to run from USB drives.

---

## 2. Backup and Restore

Under **Settings → General → Application Data Backup**:
- **Create Backup**: Export a complete archive containing chat histories, memories, character presets, channel configs, and local skills.
- **Restore Backup**: Import an existing backup archive on a new device with automated integrity checks.

---

## 3. Settings Draft Management

- **Unified Draft Lifecycle**: Edits across different settings categories (e.g., Channels, Prompts, Sub-Agents) are staged in memory drafts without being discarded when switching tabs.
- **Save All**: Review your modifications and apply everything in a single click.
