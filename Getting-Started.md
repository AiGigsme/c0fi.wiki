# Getting started

**Requirements:** Ollama + a mid-size instruct model (7B–14B handles the strict-JSON orchestration well), and `python3` (standard library only — no `pip install`) for real web search / page reading.

```bash
# 1. Start Ollama with browser origins allowed (a second instance on its own port
#    sidesteps the desktop app that owns 11434):
OLLAMA_HOST=127.0.0.1:11435 OLLAMA_ORIGINS="*" ollama serve

# 2. From this folder, launch the local engine + open the app:
./start.sh                     # search + read + MCP tools on :8790, opens the newest c0fi-v*.html
./start.sh --with-page-agent   # also starts the Page Agent bridge (real browser actions)
```

Then in the app: **Engine settings** → set the endpoint to `http://localhost:11435`, press **Enter** to connect, pick a model, **Save**. The header dot goes green. Load a demo from the dropdown and hit **⏻ Brew**.

**Standalone mode:** with *only* Ollama running (no `c0fi_server.py`), C0fi still works — Web Search and Read Page fall back through DuckDuckGo instant answers and the keyless r.jina.ai reader automatically. The local engine just upgrades quality and adds real result pages.

See the user guide (`c0fi-user-guide-v7.0.html`) §2 for the CORS details, the single-instance method, and troubleshooting.

Back to [[Home]].
