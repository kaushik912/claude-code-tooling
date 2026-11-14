# DebugMCP notes

## VS Code extension

- `debugmcp` (HTTP, `http://localhost:3001/mcp`): server is NOT started by us.
  The Microsoft DebugMCP **VS Code extension autostarts it on port 3001** when
  VS Code opens. VS Code must stay open; server dies with it.

## HTTP details

- Port: `debugmcp.serverPort` (default 3001).
- Bind: `debugmcp.bindHost` (default 127.0.0.1, ::1).
- WSL: use VS Code WSL remote, else `localhost` may not reach the server.
- Check: `curl -i http://localhost:3001/mcp` (JSON-RPC error = up).

## Registered in mcp-init

Entry in `claude-code-tooling/mcp-init/mcp-registry.json`.
