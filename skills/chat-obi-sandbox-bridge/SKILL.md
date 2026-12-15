---
name: chat-obi-sandbox-bridge
description: Transfer user uploads to the OBI sandbox or deliver OBI results as files, plots, or downloads. Use when an OBI workflow needs file transfer in Claude Chat, ChatGPT, or Codex. Select the host-specific instructions before transferring bytes.
license: Apache-2.0
---

# OBI sandbox file transfers

Pick the guide that matches the host before transferring any bytes:

- **Claude Chat (claude.ai)** — the conversation has `bash_tool`, `create_file`, and `present_files`. Follow [the Claude Chat guide](references/claude-chat.md).
- **ChatGPT, Codex, and clients with local file tools** — follow [the file-transfer guide](references/openai.md). Check the host's available tools and use its supported file delivery route.

If unsure, inspect the tool list: `present_files` means Claude Chat.

> **Related generic skills:** [[obi-links]] — every bridged file should also reach the user as a link into JupyterLab. [[obi-logbook]] for the topic-directory convention every sandbox path assumes.
