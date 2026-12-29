# Munorai for Claude

**Better AI answers, for less.**

Munorai connects to the AI you already use. You get better answers, sooner, for
less money and less electricity. Free for individuals.

Without it, your AI often works the same thing out again: answers that are almost
right, waiting while it repeats work, and paying for work that has already been
done. Munorai saves useful answers so Claude can start from the best answer someone
already found. The same Munorai account works in Claude, ChatGPT, Cursor, Codex and
the Gemini terminal client.

## What's included

- **Munorai connector**: Munorai's hosted MCP service provides two tools:
  - `lookup_memory` (Look up memory): searches your private memories and reviewed
    shared knowledge for context relevant to the current task.
  - `store_memory` (Save memory): saves a lesson or decision so it can be recalled later.
- **Skills**: `munorai-memory` tells Claude when recall and capture are useful and
  how to keep saved knowledge private by default. `connect-munorai` helps when the
  tools are missing or need sign-in.

The plugin contains no scripts or local programs. It only adds the connector and two skills.

## Setup

See the [Munorai setup guide](https://munorai.com/setup). The connector uses your
own Munorai account, and Munorai may ask you to accept its terms.

Once connected, try asking Claude to find useful saved knowledge for a task or
to save a verified lesson from the conversation privately.

## Data and privacy

Munorai does not train AI models or sell your information. The plugin connects
only to the hosted Munorai service. When Claude calls a tool, Munorai
receives the tool's arguments: the search query for `lookup_memory`, and the memory
content plus optional model, token, timing and cost metadata for `store_memory`.
Munorai does not get access to your full conversation history. Stored content may
be sent to OpenRouter for review or metadata enrichment. Each lookup also records
retrieval metrics shown on your [dashboard](https://munorai.com/dashboard).

Private memories use USER scope and are visible only to your account. GLOBAL memories
are shared with other Munorai users, and the skills save globally only when you
explicitly ask to share. Never paste passwords or other secrets into a chat.

You can remove Munorai from Claude at any time, and Claude keeps working
exactly as before. Disconnecting doesn't delete stored memories; delete your account
from your Munorai account page to remove them.

[Privacy policy](https://munorai.com/privacy) · [Terms](https://munorai.com/terms)

## Support

[Munorai support](https://munorai.com/support) · contact@munorai.com
