# MCP Server Dash (Dropbox)

## What This Is
MCP (Model Context Protocol) server exposing Dropbox Dash search and file metadata retrieval. Enables Claude, Cursor, and other MCP clients to search company content indexed by Dropbox Dash.

## Repo
- **GitHub:** github.com/dropbox/mcp-server-dash (upstream/fork)
- **License:** Apache 2.0

## Tech Stack
- Python 3.10+, FastMCP
- Dropbox SDK, httpx (async HTTP)
- Pydantic (validation), keyring (secure token storage)
- Package manager: `uv`

## Running
```bash
uv sync
export APP_KEY=your_dropbox_app_key
uv run src/mcp_server_dash.py
# or: make run
```

## Key Files
```
src/
├── mcp_server_dash.py      # Main MCP server + tool definitions (659 lines)
├── dash_api.py             # Typed async Dropbox Dash HTTP client
├── token_store.py          # Secure token persistence (keyring/JSON)
├── auth_pkce.py            # PKCE OAuth flow
└── renderer.py             # Search result formatting
```

## MCP Tools
1. `dash_get_auth_url` — Initiate OAuth
2. `dash_authenticate(auth_code)` — Complete OAuth
3. `dash_company_search(query, file_type, connector, max_results)` — Search Dash
4. `dash_get_file_details(uuid)` — File metadata + preview

## Environment
```
APP_KEY=          # Required — Dropbox OAuth app key
LOG_LEVEL=WARNING # Optional
```

## Dev Commands
```bash
make test          # pytest with coverage
make lint          # ruff
make typecheck     # mypy
make fmt-all       # format + fix
make debug         # MCP Inspector
```

## Token Storage
Tokens in system keyring, fallback: `~/.mcp-server-dash/dropbox_token.json`
Clear: `uv run src/mcp_server_dash.py --clear-token`
