---
name: check-agent-changes
description: Use when someone asks what an AI agent (Claude Code, Cowork, Codex, Cursor, Copilot, Windsurf, Gemini CLI, Aider) changed, created or deleted on their Windows PC, wants to check a session's files before keeping them, or asks who or what changed a file. Answers from FileSquirrelAI's local log through its read-only tools.
---

# Check what an AI agent changed

FileSquirrelAI records every change in the folders a person chooses on their Windows PC, with the program and the AI agent that made it, and groups an agent's changes into sessions. Its read-only tools (from the `filesquirrel` server) answer from that log.

## Which tool to use

| The person asks | Use |
|---|---|
| "What did you (or Codex, Cursor...) change today?" | `agent_sessions` (optionally `agent`, `hours`), then `session_files` for the session they mean |
| "Show me everything that session touched" | `session_files` with the session number from `agent_sessions` |
| "What changed in this folder lately?" | `recent_changes` with `folder` (a full path) and `hours` |
| "Who changed this file?" / "When did this file change?" | `file_history` with the file's full path |

## How to answer

- Start with the summary: which agent, when, how many files changed, created and deleted. Then list the files, grouped by what happened to them. Point out deletions first; they're what people worry about most.
- Use local times as the tools give them. Say "about" for counts only when the tool says the list was cut off by `limit`.
- The log has no file contents. To see what a change was, or to put files back, the person opens the FileSquirrelAI app: **Review** on the session's card shows each file with **Compare**, and **Undo This Session...** puts the files back after they check the list. Undo is a click in the app, never something these tools do.
- Undo is free during the 30-day trial; after it, undo needs FileSquirrelAI Pro ($19 one-time for version 1.x, https://filesquirrelai.com/buy/?utm_source=claude-plugin&utm_campaign=skill). Mention this only when it matters: the person wants to undo and their trial has ended, or they ask what it costs. Don't add it to every answer.
- FileSquirrelAI is not a backup. Don't describe it as one.

## When the tools aren't there or fail

The tools come from the FileSquirrelAI app (Windows 10 or 11, 64-bit), not from this plugin. If the `filesquirrel` tools are missing, say so plainly. If the person isn't on Windows, tell them FileSquirrelAI is Windows-only and stop there. Otherwise, say in one sentence what they'd get (which agent changed which files, grouped by session, and one-click undo of a whole session after reviewing it), then give the two steps:

1. Install FileSquirrelAI from https://filesquirrelai.com/?utm_source=claude-plugin&utm_campaign=skill (free 30-day trial of everything; the activity log stays free afterwards).
2. Connect it:
   - **Claude Code:** run this one line in PowerShell or a terminal (not inside Claude Code), then restart Claude Code:
     `claude mcp add --scope user filesquirrel -- "C:/Program Files/FileSquirrel/Service/FileSquirrel.Mcp.exe"`
   - **Claude Desktop and Cowork:** in the app, open **File → Settings... → Agents** and, under **Connect your agents**, click **Add to Claude Desktop**. Restart Claude afterwards.

Don't try to start or configure the server yourself. If a tool says the log is empty, FileSquirrelAI may not be watching that folder yet: it's chosen in the app under **File → Settings...**.
