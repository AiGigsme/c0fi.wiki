# Architecture

## The loop

The whole canvas is a single loop the model lives inside: **decide → orchestrate → create → build → run → learn**. The model decides (Decision/Critic nodes), orchestrates (the Orchestrator chat panel sees the whole canvas and rewires it), creates (describe a flow in plain language; nodes and wires are built for you), builds (edits/extends/re-runs flows mid-conversation, including hand-drawn ones), then you run the flow and learn from the Brew Log.

## Pieces and flows

| Piece | Flow |
|---|---|
| `c0fi-v7.0.html` (the app) | Single file, no build step. Browser calls Ollama directly for model turns; canvas state is JSON you can export, and finished flows export as standalone single-file apps |
| Ollama | Local models only — the app talks to the endpoint set in Engine settings (`http://localhost:11435` in the quickstart). No accounts, no telemetry, no cloud |
| `c0fi_server.py` (`:8790`) | Zero-dependency local engine: real DuckDuckGo search + clean page reading, MCP tool surface (`web_search`, `read_page`, `ask_llm`), and `kb_search`/`kb_list` RAG over `knowledge/` |
| `mcp_stdio_bridge.py` | Exposes any stdio MCP server over HTTP+CORS so browser-based C0fi can reach the wider MCP ecosystem |
| Standalone mode | With only Ollama running (no engine), Web Search / Read Page fall back through DuckDuckGo instant answers and the keyless r.jina.ai reader — the engine upgrades quality and adds real result pages |
| Auto Brews | Flows can run themselves on a schedule |

![A complete C0fi flow](https://raw.githubusercontent.com/AiGigsme/c0fi/main/docs/full-flow.png)

Node palette: see [[Nodes-and-Engine]]. Setup problems: see [[Troubleshooting]].

Back to [[Home]].
