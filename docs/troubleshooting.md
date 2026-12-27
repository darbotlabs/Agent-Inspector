# Troubleshooting

## Proxy is unreachable

1. Confirm the proxy has started and is listening on the configured
   `SERVER_PORT` (`6277` by default).
2. Request `http://localhost:6277/health`; the verified response is
   `{"status":"ok"}`.
3. If the proxy address is not the default, set `MCP_PROXY_FULL_ADDRESS` in the
   UI or pass the matching query parameter.

The client performs this health check before creating an MCP transport and
reports an error-connecting-to-proxy state if it fails.
([health-check evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/lib/hooks/useConnection.ts#L242-L287))

## Proxy returns 401

Copy the session token printed at proxy startup into the UI's **Proxy Session
Token** field. The proxy expects it as `Bearer` in the `x-mcp-proxy-auth`
header. Alternatively, start both services with an explicit
`MCP_PROXY_AUTH_TOKEN`.

Disabling authentication with `DANGEROUSLY_OMIT_AUTH` is implemented, but is
not recommended. Do not confuse the proxy token with an MCP server credential;
the client sends the server credential through `Authorization` or a configured
custom header.
([proxy authentication evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L95-L153),
[client header evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/lib/hooks/useConnection.ts#L300-L345))

## Origin is rejected

The proxy accepts the client origin derived from `CLIENT_PORT` by default. If
the browser uses a different origin, set a comma-separated `ALLOWED_ORIGINS`
value that includes the exact origin, including scheme and port. A mismatch is
rejected with HTTP 403 by design.
([origin validation evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L98-L121))

## Stdio command cannot be found

Verify the command is available in the environment where the inspector is
running and check command and argument quoting. The proxy watches the child
stderr stream for `MODULE_NOT_FOUND` and closes failed transports; other stderr
is forwarded to the client as notifications.
([stdio evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L369-L430))

## Remote server returns 404 or refuses the connection

- For SSE, confirm the selected URL is the server's SSE endpoint.
- For Streamable HTTP, confirm the URL points to the server's `/mcp` endpoint.
- Confirm the remote server is running and is reachable from the inspector
  proxy process.

The proxy has explicit diagnostics for HTTP 401/404, connection refusal, and a
missing SSE endpoint.
([remote error evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L436-L483),
[bridge diagnostics](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/mcpProxy.ts#L6-L14))

## Build or formatting check fails

Run the same checks used by the repository:

```bash
npm run prettier-fix
npm run lint
npm test
npm run build
```

If a dependency installation or generated build tree is stale, use the project
`npm run clean` only when discarding installed/generated content is acceptable;
that script removes `node_modules`, build outputs, and the lockfile before
reinstalling.
([script evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/package.json#L28-L49))
