# Agent MCP Inspector documentation

This folder is the repository-owned documentation hub for Agent MCP Inspector.
It uses Markdown because this revision does not contain a documentation
framework or renderer configuration. [`index.html`](index.html) is a
dependency-free static preview, not a generated site; Markdown is the source of
truth.

## Start here

- [Setup and quick start](setup.md) — install requirements, published CLI/UI
  commands, and local development workflows.
- [Architecture and APIs](architecture.md) — client, proxy, transport, route,
  CLI, and Microsoft integration boundaries.
- [Configuration](configuration.md) — ports, authentication, origins, request
  defaults, query parameters, and JSON server configuration.
- [Troubleshooting](troubleshooting.md) — symptoms mapped to implemented error
  paths and checks.

## Documentation conventions

- **Verified fact:** extracted from executable source, manifests, workflows, or
  retained README content.
- **Inferred design:** a summary or diagram that helps explain relationships
  but is not itself an API or configuration contract.

Substantive factual claims link to source at revision
[`86cc0827fc7388cc19a790fb0dc3c12ac1089e39`](https://github.com/darbotlabs/Agent-Inspector/commit/86cc0827fc7388cc19a790fb0dc3c12ac1089e39).
This is evidence for the base revision inspected while creating the guides; the
repository's current files remain the authoritative implementation.

## Preview and publication

No Pages workflow or docs publishing configuration is present in the
[reviewed workflow inventory](https://github.com/darbotlabs/Agent-Inspector/tree/86cc0827fc7388cc19a790fb0dc3c12ac1089e39/.github/workflows).
Open `docs/index.html` directly in a browser for the static preview. Publication
to GitHub Pages is intentionally not configured or attempted by these docs.
