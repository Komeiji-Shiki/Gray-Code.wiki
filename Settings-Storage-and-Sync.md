# Settings, Storage, and Sync

[简体中文](Settings-Storage-and-Sync-zh-CN) · [Home](Home)

## Where data lives

On Windows, default task data is in %APPDATA%\GrayCode\platform-data. It includes conversation history, workspace bindings, runs, checkpoints, and ordinary memory. Project source files remain in their own directories. The --data option selects a separate task-data directory for development or controlled migration. A full backup needs the relevant task data and project directories.

The installed edition uses local task data. The portable edition adds portable-data beside the program. Its settings.enc and profile.key together carry encrypted configuration, including channels, prompts, MCP, user Skills, and appearance. Keep both files together. Possession of both the encrypted settings and the key may allow decryption, so protect the portable drive.

Imported memory libraries explicitly placed in portable-data/memory-storage can travel with it. Ordinary memory, chats, checkpoints, source projects, and bot account authorization remain local. An archive containing original library files without the memory body is not a complete portable library.

## Updates and migration

Use the installed edition's update controls. Offline updates need the matching full package and manifest. For portable updates, save work, fully exit GrayCode, replace program files, and preserve portable-data. Public release ZIPs should contain application files rather than personal settings.

Copy the whole portable program folder to move its settings and selected imported memories. To move old chats, checkpoints, or ordinary memory, also restore a backup of the local task data. To keep editing code, move the project directory too. Older binaries may not read a newer storage format; pair a program rollback with its matching data backup.

## Settings and authorization

Settings contains channels, tools, execution policy, MCP, prompts, memory, remote access, developer tools, appearance, and updates. A model API key authorizes access to a provider. Account and Authorization controls the identities and workspace/tool permissions of Web or bot users. It does not mean the same thing as the provider key.

[Getting Started](Getting-Started) · [FAQ](FAQ)
