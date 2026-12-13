# Nodes and engine

## Nodes

`Trigger` · `C0fi Think` · `Decision` · `Code Branch` · `For Each` · `Gather` (join/barrier → array) · `Web Search` · `Read Page` · `Tool Server` (MCP) · `Watch Task` · `HTTP Request` · `Transform` (JS) · `Memory` (shared blackboard) · `Critic Loop` · `Interaction` (live chat) · `Output` · `Escalate` (hand off to a human, with the reason).

Drag them from the palette, or just describe what you want in the Orchestrator and let C0fi wire it.

## What's in the box

| File | What it is |
| --- | --- |
| `c0fi-v7.0.html` | The whole app — canvas, node palette, Orchestrator, Build App, Auto Brews, 21 demos. One file, no build step. |
| `c0fi-user-guide-v7.0.html` | Complete guide (setup, every node, MCP, the brew model, Auto Brews, recipes, troubleshooting). |
| `c0fi_server.py` | Zero-dependency local engine on `:8790` — real DuckDuckGo search + clean page reading, an MCP tool surface (`web_search`, `read_page`, `ask_llm`), and `kb_search`/`kb_list` RAG over `knowledge/`. |
| `mcp_stdio_bridge.py` | Generic adapter that exposes any stdio MCP server over HTTP+CORS, so browser-based C0fi can reach the wider MCP ecosystem. |
| `start.sh` | Launcher — starts the engine, opens the newest app version, cleans up its children on `Ctrl+C`. |
| `knowledge/` | Sample RAG collections: `coffee/` (a demo shop KB), `cofi-guide/` (C0fi's own docs), `user-docs/` (drop your own `.txt`/`.md` here). |
| `test/` | Headless jsdom test harness. |
| `archive/` | Every earlier `c0fi-vX.Y.html` and user guide, kept for reference and the test self-check. |

Back to [[Home]].
