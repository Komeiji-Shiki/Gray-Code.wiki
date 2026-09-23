# Extensions and Long-Term Memory

[简体中文](Extensions-and-Memory-zh-CN) · [Home](Home)

## External capabilities

Configure MCP servers in Settings to use tools supplied by trusted local commands or network services. Skills are instructions loaded when needed, so they need not be repeated in every prompt. Sub-Agents have their own prompts and tool limits and suit independent tasks; background results return to the main conversation. Development settings also allow ACP coding agents. Saving an agent profile does not start that external program.

## Memory and imported libraries

Long-term memory can retain conventions and knowledge in global or workspace scopes. Imported libraries preserve their sources and original files. Review imported content and control recall in the library view. Unreviewed imports do not enable automatic recall by default.

For the portable edition, only imported memory libraries explicitly placed in portable-data/memory-storage synchronize between machines. At startup GrayCode merges the library with local records; changes, deletions, and recall settings are written back to the portable copy. Ordinary local memory, chats, project files, and bot authorization do not move merely because the program folder is copied.

[Settings, Storage, and Sync](Settings-Storage-and-Sync) explains backup and migration boundaries. Avoid storing API keys, tokens, or other credentials as memories.
