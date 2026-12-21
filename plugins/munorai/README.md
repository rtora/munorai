# Munorai for Claude

**Better AI answers, for less.**

Munorai connects to the AI you already use. You get better answers, sooner, for
less money and less electricity. Free for individuals.

Without it, your AI often works the same thing out again: answers that are almost
right, waiting while it repeats work, and paying for work that has already been
done. Munorai saves useful answers so Claude can start from the best answer someone
already found. The same Munorai account works in Claude, ChatGPT, Cursor, Codex and
Gemini CLI.

## What's included

- **Munorai connector**: the hosted MCP server at `https://api.munorai.com/mcp`
  (Streamable HTTP), declared in `.mcp.json`. It provides two tools:
  - `lookup_memory` (Look up memory): searches your private memories and reviewed
    shared knowledge for context relevant to the current task.
  - `store_memory` (Save memory): saves a lesson or decision so it can be recalled later.
- **Skills**: `munorai-memory` tells Claude when recall and capture are useful and
  how to keep saved knowledge private by default. `connect-munorai` helps when the
  tools are missing or need sign-in.

The plugin contains no scripts, hooks or local executables.

## Setup

1. Install the plugin and enable its Munorai connector. In Claude Code, run:

   ```
   /plugin install munorai --marketplace rtora/munorai
   ```

2. Sign in with your own Munorai account in the browser window that opens (OAuth).
   No API key is needed. Accept Munorai's terms if prompted.
3. Try: "Find useful saved knowledge for this task" or "Save the verified lesson
   from this conversation privately."

You can create an account at https://munorai.com/signup. Setup help is at
https://munorai.com/setup.

## Data and privacy

Munorai does not train AI models or sell your information. The plugin talks only
to `api.munorai.com`. When Claude calls a tool, Munorai
receives the tool's arguments: the search query for `lookup_memory`, and the memory
content plus optional model, token, timing and cost metadata for `store_memory`.
Munorai does not get access to your full conversation history. Stored content may
be sent to OpenRouter for review or metadata enrichment. Each lookup also records
retrieval metrics shown on your dashboard at https://munorai.com/dashboard.

Private memories use USER scope and are visible only to your account. GLOBAL memories
are shared with other Munorai users, and the skills save globally only when you
explicitly ask to share. Never paste passwords or tokens into a chat.

You can remove Munorai from Claude's settings at any time, and Claude keeps working
exactly as before. Disconnecting doesn't delete stored memories; delete your account
from your Munorai settings to remove them.

Privacy policy: https://munorai.com/privacy · Terms: https://munorai.com/terms

## Support

https://munorai.com/support · contact@munorai.com
