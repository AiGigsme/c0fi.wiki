# C0fi

**Single-file visual workflow builder where your local LLM builds, wires, and runs the flows — n8n-style canvas, 100% on your machine via Ollama.**

C0fi is in the spirit of n8n, rebuilt around one inversion — the whole canvas is a single loop the model lives inside: **decide → orchestrate → create → build → run → learn**. Via Ollama, the model decides (Decision/Critic nodes), orchestrates (a chat panel that sees the whole canvas and rewires it), creates (describe a flow in plain language and it builds the nodes and wires), and builds (edits, extends, and re-runs flows mid-conversation) — then you run the flow and learn from what comes back in the Brew Log.

Everything runs in one HTML file against your own Ollama. No accounts, no telemetry, no cloud. Flows export as JSON you own; finished flows export as standalone single-file apps; and flows can run themselves on a schedule (Auto Brews).

## Start here

- [[Getting-Started]] — Ollama setup, `./start.sh`, standalone mode
- [[Nodes-and-Engine]] — the node palette and what's in the box
- [[Architecture]] — the decide→orchestrate→build→run→learn loop and its pieces
- [[Troubleshooting]] — engine offline, search, decisions, ports, knowledge base

- App: `c0fi-v7.0.html`; full user guide: `c0fi-user-guide-v7.0.html` (open in a browser)

Source and canonical description: https://github.com/AiGigsme/c0fi (README.md)

## In the app

![C0fi — the self-consistency + verify demo on the canvas, with the Orchestrator panel](https://raw.githubusercontent.com/AiGigsme/c0fi/main/docs/screenshot.png)
