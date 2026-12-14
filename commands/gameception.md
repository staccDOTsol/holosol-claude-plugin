---
description: Rank all 25 live verifiable ecosystem games and compute a cross-arena quarter-Kelly allocation
---

Use the `gameception` MCP server (`https://gameception.games/mcp`) for: $ARGUMENTS

1. Call `gameception_scoreboard` to fetch all 25 live aggregated verifiable games across Wave 0, Qwencoin, and Holosol Combos.
2. Call `gameception_meta_allocator` with the user's bankroll (or a clear default) to return deterministic quarter-Kelly sizing ($0 to zero or negative EV games).
3. Summarize top live EV opportunities in a compact table.
