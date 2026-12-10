<div align="center">

# HexStrike Security Arsenal

<p>Local-first security workstation: 156-tool catalog, loopback auditors, and MCP stdio server on <code>127.0.0.1:8138</code>.</p>

![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Version: 3.2.0](https://img.shields.io/badge/version-3.2.0-informational?style=flat-square)
![Python: 3 stdlib](https://img.shields.io/badge/python-3_stdlib-green?style=flat-square)
![Tests: pytest](https://img.shields.io/badge/tests-pytest-lightgrey?style=flat-square)

</div>

| Tools catalog | MCP tools | Default bind | Test suite |
| --- | --- | --- | --- |
| 156 in `ui/src/data/tools.json` | 8 in `mcp_server.py` | `127.0.0.1:8138` (`server.py`) | `tests/test_hexstrike.py` |

## 30-Second Quickstart

```bash
python3 server.py --port 8138
hexstrike-arsenal status --json
hexstrike-arsenal list --min-score 10 --json
hexstrike-arsenal scan 127.0.0.1 --ports 22,3000,8138 --json
hexstrike-arsenal headers --url http://127.0.0.1:8138 --json
pytest -q tests/test_hexstrike.py
```

## How It Fits Together

```mermaid
flowchart LR
    CLI["cli.py / bin/hexstrike-arsenal"] --> SRV["server.py :8138"]
    TUI["bin/hexstrike-arsenal-tui"] --> SRV
    MCP["mcp_server.py (stdio)"] --> ENG["shared engines: scan, headers, entropy, audit"]
    SRV --> API["/api/tools, /api/cmd, /api/scan, /api/headers, /api/entropy, /api/audit"]
    UI["public/index.html"] --> API
```

## CLI / API Reference

| Area | Command / Route | Source |
| --- | --- | --- |
| List catalog | `hexstrike-arsenal list [--category Web] [--min-score N] [--json]` | `cli.py` |
| Build command | `hexstrike-arsenal cmd nmap 127.0.0.1 [--json]` | `cli.py` |
| Port probe | `hexstrike-arsenal scan 127.0.0.1 --ports 22,80,443 [--json]` | `cli.py` |
| Header audit | `hexstrike-arsenal headers --url http://127.0.0.1:8138 [--json]` | `cli.py` |
| Entropy check | `hexstrike-arsenal entropy --file README.md [--json]` | `cli.py` |
| Repo audit | `hexstrike-arsenal audit --path . [--json]` | `cli.py` |
| Report / status | `hexstrike-arsenal report 127.0.0.1`, `hexstrike-arsenal status [--port 8138]` | `cli.py` |
| Serve / MCP | `hexstrike-arsenal serve [--port 8138]`, `hexstrike-arsenal mcp` | `cli.py`, `mcp_server.py` |
| Health / status | `GET /health`, `GET /api/status`, `GET /api/tools`, `GET /api/scan` | `server.py` |
| Audit routes | `POST /api/headers`, `POST /api/entropy`, `POST /api/audit` | `server.py` |
| Node launcher | `bin/hexstrike.js` (`hexstrike`, `hexstrike-terminal`) | `package.json` |
| Backend (optional) | `python3 backend/main.py` (FastAPI on `127.0.0.1:8000`) | `backend/main.py` |

MCP tools (`mcp_server.py`, stdio, JSON-RPC 2.0): `hexstrike_list_tools`, `hexstrike_generate_cmd`, `hexstrike_port_scan`, `hexstrike_target_intel`, `hexstrike_generate_report`, `hexstrike_audit_headers`, `hexstrike_shannon_entropy`, `hexstrike_audit_repo`.

<details>
<summary>Repository tree</summary>

```
.
├── bin/hexstrike-arsenal        # portable wrapper -> cli.py
├── bin/hexstrike-arsenal-tui    # Braille status TUI (:8138 + catalog)
├── bin/hexstrike.js             # node launcher (package.json bin)
├── cli.py                       # list, cmd, scan, headers, entropy, audit, report, status, serve, mcp
├── server.py                    # stdlib HTTP daemon, default 127.0.0.1:8138
├── mcp_server.py                # 8-tool MCP stdio server (v3.2.0)
├── backend/main.py              # optional FastAPI backend (:8000)
├── public/index.html            # single-file workstation UI
├── ui/src/data/tools.json       # 156-tool catalog
├── tests/test_hexstrike.py      # pytest suite (npm test -> pytest tests/)
├── package.json                 # scripts: dev:ui, build:ui, start:backend, test
└── LICENSE                      # MIT
```

</details>

## License

MIT — see [LICENSE](/home/zoth/agents/repos/1nc0gn30__NullAI-HexStrike-AI-Terminal/LICENSE).

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) · [NullAI Platform](https://nullai.tech)
