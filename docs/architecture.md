# Architecture and APIs

## Verified component map

Agent MCP Inspector is an npm workspace with three runtime components:

1. **Client** — React 18 UI built with Vite. It connects to the local proxy and
   provides tools, resources, prompts, roots, sampling, logging, notifications,
   OAuth, and Microsoft integration surfaces.
2. **Proxy server** — Express process that authenticates browser requests and
   creates an MCP client transport to the selected server.
3. **CLI** — Commander-based entry point that connects directly to a local or
   remote MCP server and prints JSON results.

The client and CLI behavior is implemented in the
[client application](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/App.tsx#L400-L589)
and
[CLI dispatcher](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/cli/src/index.ts#L34-L149).
The npm workspace boundary is defined in the
[root manifest](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/package.json#L18-L22).

**Inferred request flow:**

```text
browser UI -> authenticated local proxy -> selected MCP transport -> MCP server
CLI       -> selected MCP transport --------------------------------> MCP server
```

This diagram summarizes the verified connection code; it is not an additional
protocol or service.

## Transport workflow

For each connection, the client checks the proxy `/health` endpoint, adds the
configured proxy token, and selects one of:

- stdio: proxy `/stdio`, with `command`, `args`, and JSON `env`;
- SSE: proxy `/sse`, with `url`;
- Streamable HTTP: proxy `/mcp`, with `url`.

The proxy creates the corresponding SDK client transport and bridges JSON-RPC
messages in both directions. SSE connections continue through `/message`.
([client connection evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/lib/hooks/useConnection.ts#L242-L450),
[transport evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L158-L223),
[bridge evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/mcpProxy.ts#L18-L67))

## Local proxy HTTP surface

| Route      | Methods                 | Verified role                                                 |
| ---------- | ----------------------- | ------------------------------------------------------------- |
| `/health`  | `GET`                   | Returns `{ "status": "ok" }`; no proxy middleware.            |
| `/config`  | `GET`                   | Returns the default environment, command, and arguments.      |
| `/stdio`   | `GET`                   | Opens an SSE connection used to proxy a spawned stdio server. |
| `/sse`     | `GET`                   | Opens an SSE connection to an SSE MCP server.                 |
| `/message` | `POST`                  | Delivers browser SSE messages using `sessionId`.              |
| `/mcp`     | `GET`, `POST`, `DELETE` | Manages Streamable HTTP proxy sessions.                       |

Routes are implemented in
[the proxy entry point](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/index.ts#L237-L527).
Except for `/health`, these operational routes use origin validation and proxy
authentication.

## CLI operations

The CLI supports:

| Operation                  | Required companion options                                   |
| -------------------------- | ------------------------------------------------------------ |
| `tools/list`               | none                                                         |
| `tools/call`               | `--tool-name`; repeat `--tool-arg KEY=VALUE` as needed       |
| `resources/list`           | none                                                         |
| `resources/read`           | `--uri`                                                      |
| `resources/templates/list` | none                                                         |
| `prompts/list`             | none                                                         |
| `prompts/get`              | `--prompt-name`; optional repeated `--prompt-args KEY=VALUE` |
| `logging/setLevel`         | `--log-level`                                                |

The operation table is extracted from the
[CLI switch and option parser](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/cli/src/index.ts#L86-L274).

## Microsoft integration boundary

The client includes Microsoft configuration and Graph helpers, while the server
contains Microsoft authentication and Power Platform CLI integration. These are
optional integration surfaces; the core MCP proxy and CLI workflows above do not
claim that Microsoft credentials or services are required.

See the implementation paths:

- [client Microsoft modules](https://github.com/darbotlabs/Agent-Inspector/tree/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/src/lib/microsoft)
- [server Microsoft modules](https://github.com/darbotlabs/Agent-Inspector/tree/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/server/src/microsoft)

**Inferred boundary:** Microsoft support augments the inspector rather than
replacing its transport abstraction. The verified source folders establish the
boundary, but this sentence is a design summary rather than a formal contract.
