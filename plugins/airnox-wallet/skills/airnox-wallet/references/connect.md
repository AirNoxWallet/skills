# Connecting an MCP client to AirNox Wallet

The person does this in AirNox Wallet; the agent only explains it.

1. In AirNox Wallet, open the MCP settings, switch MCP on and add a client. The wallet shows the client's token once,
   and keeps only a hash of it.
2. Choose a transport:
   - **stdio (not on Windows)**: with AirNox Wallet running, the client launches `AirNoxWallet --mcp-stdio` with the
     environment variable `AIRNOX_MCP_TOKEN` set to the token. `AIRNOX_MCP_SOCKET` names another socket (rarely
     needed). The token is handed only to a wallet running as the same user.
   - **HTTP (the only transport on Windows)**: HTTP is off by default; switch it on in the MCP settings and note the
     port. The endpoint is `http://127.0.0.1:<port>/mcp`, `POST` only, with `Authorization: Bearer <token>` and
     `Content-Type: application/json`. The `Host` header must be `127.0.0.1:<port>` or `localhost:<port>`, and a
     browser `Origin` is refused unless the person listed it. Requests in the 2026-07-28 revision also carry
     `MCP-Protocol-Version` and `Mcp-Method`, and a `tools/call` carries `Mcp-Name`, each matching the body.
3. Enable the wallets or addresses the agent may use, and set the limits. No wallet or address is visible until it is
   enabled. A new policy allows the nine read tools at the global level, no write tool and no cap: a write needs its
   tool allowed and a limit set. A wallet held on a paired device has its scope set on that device.

The token goes into the client's configuration file or settings, typed by the person. It is never pasted into a chat.
A token can be revoked in the same settings; a revoked client is refused (error 1006 over stdio, HTTP 401).
