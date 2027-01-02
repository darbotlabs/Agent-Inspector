# Configuration

## Runtime environment

| Variable                | Default or behavior                                  | Source evidence                                                                                                                                      |
| ----------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CLIENT_PORT`           | `6274`                                               | [startup defaults](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L241-L253)        |
| `SERVER_PORT`           | `6277`                                               | [startup defaults](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L241-L253)        |
| `HOST`                  | `localhost` for client and proxy                     | [proxy bind](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L531-L538)              |
| `MCP_PROXY_AUTH_TOKEN`  | generated 32-byte random hex token when absent       | [token creation](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L251-L253)          |
| `DANGEROUSLY_OMIT_AUTH` | false when unset; any set value disables proxy auth  | [authentication condition](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L95-L153) |
| `ALLOWED_ORIGINS`       | client origin only; comma-separated override         | [origin validation](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L98-L121)        |
| `MCP_AUTO_OPEN_ENABLED` | opens the browser unless exactly `false`             | [browser launch](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L146-L151)          |
| `MCP_ENV_VARS`          | JSON object merged into the stdio server environment | [environment merge](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L32-L35)         |

Do not expose the proxy to untrusted networks: it can spawn local processes and
make configured network requests. Keep authentication enabled and retain
local-only binding unless the environment is explicitly trusted.

## Browser configuration

The client persists these request values:

| Setting                                 |            Default |
| --------------------------------------- | -----------------: |
| `MCP_SERVER_REQUEST_TIMEOUT`            |         `10000` ms |
| `MCP_REQUEST_TIMEOUT_RESET_ON_PROGRESS` |             `true` |
| `MCP_REQUEST_MAX_TOTAL_TIMEOUT`         |         `60000` ms |
| `MCP_PROXY_FULL_ADDRESS`                |              empty |
| `MCP_PROXY_AUTH_TOKEN`                  | empty session item |

([default value evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/lib/constants.ts#L25-L67))

The client supports corresponding query parameters; when a query parameter
and persisted browser value both exist, the existing README states that the
query parameter takes precedence.

Initial transport examples:

```text
http://localhost:6274/?transport=sse&serverUrl=http://localhost:8787/sse
http://localhost:6274/?transport=streamable-http&serverUrl=http://localhost:8787/mcp
http://localhost:6274/?transport=stdio&serverCommand=npx&serverArgs=arg1%20arg2
```

## Server configuration files

The CLI launcher accepts `--config PATH --server NAME`; both options are
required together. A selected object supports `command`, optional `args`, and
optional `env`.

```json
{
  "mcpServers": {
    "example": {
      "command": "node",
      "args": ["build/index.js"],
      "env": {
        "EXAMPLE": "value"
      }
    }
  }
}
```

Use it with:

```bash
npx @darbotlabs/agent-mcp-inspector --cli \
  --config ./mcp.json --server example \
  --method tools/list
```

([loader evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/cli/src/cli.ts#L89-L220),
[sample file](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/sample-config.json))

The JSON file is a server launch configuration, not a proxy security
configuration.
