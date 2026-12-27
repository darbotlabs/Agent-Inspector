# Setup and quick start

## Verified prerequisites

- Node.js 22.7.5 or newer is required by the root manifest. The workspace
  declares `>=22.7.5`, while the retained README states `^22.7.5`.
  ([manifest evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/package.json#L48-L50))
- The project is an npm workspace containing `client`, `server`, and `cli`.
  ([workspace evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/package.json#L18-L22))

Install the repository dependencies:

```bash
npm install
```

## Published UI workflow

Launch the web inspector:

```bash
npx @darbotlabs/agent-mcp-inspector
```

Launch it with a local stdio server command:

```bash
npx @darbotlabs/agent-mcp-inspector node build/index.js
```

Pass environment values with repeated `-e KEY=VALUE` options. Use `--` before a
server argument that would otherwise be interpreted as an inspector option.
The launcher defaults to client port 6274 and proxy port 6277 and forwards the
command, arguments, and environment to the proxy.
([launcher evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L14-L31),
[argument evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/client/bin/start.js#L211-L253))

## Published CLI workflow

The CLI requires a target and an MCP method:

```bash
npx @darbotlabs/agent-mcp-inspector --cli node build/index.js --method tools/list
npx @darbotlabs/agent-mcp-inspector --cli https://example.test/mcp \
  --transport http --method tools/list
```

Supported methods are `tools/list`, `tools/call`, `resources/list`,
`resources/read`, `resources/templates/list`, `prompts/list`, `prompts/get`,
and `logging/setLevel`. Commands use stdio. URL paths ending in `/mcp` select
Streamable HTTP, paths ending in `/sse` select SSE, and other URLs currently
default to SSE.
([CLI method evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/cli/src/index.ts#L34-L149),
[option evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/cli/src/index.ts#L190-L274))

## Repository development

```bash
npm run dev       # client and TypeScript server in development mode
npm run build     # server, client, then CLI production builds
npm start         # production client and server
npm test          # Prettier check and client Jest tests
npm run test-cli  # CLI test script
npm run test:e2e  # client Playwright E2E suite
npm run lint      # Prettier check and client ESLint
```

These commands come from the root package scripts.
([script evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/package.json#L23-L49))

The checked CI workflow installs dependencies, checks version consistency,
runs client lint and Jest, and builds all workspaces.
([CI evidence](https://github.com/darbotlabs/Agent-Inspector/blob/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/.github/workflows/main.yml#L10-L38))

**Inferred workflow:** use `npm run dev` while changing this repository and the
published `npx` command when inspecting another MCP server. This is a usage
summary derived from the verified launcher and workspace scripts, not a new
launcher API.
