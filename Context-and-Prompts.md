# Context and Prompts

[简体中文](Context-and-Prompts-zh-CN) · [Home](Home)

Chat, Code, and Character in the top-left menu describe conversation scenarios. Code, Design, Plan, Ask, Review, and other selections below the input are configurable prompt presets. Switching scenarios keeps the current conversation. Edit preset entries and order in Settings → Prompts.

## What enters a model request

A request may contain system instructions, actual chat history, the current message, file or image attachments, tool declarations, memory, and dynamic context. Preset entries determine message role and placement. A history entry inserts actual conversation history; regular entries contribute their configured text. Dynamic content may include current workspace files, TODOs, or open editors when the template references them.

When dynamic content has not changed, an entry that would contain only explanatory wording is omitted instead of being repeated. Ordinary desktop chats also do not receive a generic post-authentication task-identity message. Bot permissions are still enforced by the service. User-authored static prompt content stays in place.

## Keep context useful

The latest dynamic context is suitable for routine use. Preserving every turn's dynamic context can help tasks that depend on past workspace state but increases request size. Automatic or manual summarization can shorten older history. Preview the complete prompt before sending to inspect the history, attachments, and tools actually included.

Attach specific relevant files or directories in the input instead of adding an entire project indiscriminately. Whether the model can interpret images, PDFs, or video depends on the selected channel. See [Models and Channels](Models-and-Channels).
