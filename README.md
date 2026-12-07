# rigfit

PC hardware decisions: compatibility checks, GPU recommendations and full build analysis. rigfit is a local forwarding client for the hosted MCP service at www.entyrax.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`check_compatibility`** — Verifica compatibilidade e qualidade de pairing entre dois componentes (CPU+Mobo, CPU+GPU, GPU+Monitor). Required: `entity_a`, `entity_b`.
- **`recommend_gpu_by_context`** — Recomenda top GPUs dado contexto: resolução (1080p/1440p/4k), uso (gaming-aaa/gaming-competitive/produtividade) e orçamento em BRL. Required: `resolution`, `use_case`, `budget_brl`.
- **`analyze_build`** — Analisa um build CPU+Mobo+GPU. Required: `cpu_slug`, `mobo_slug`, `gpu_slug`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/rigfit mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "rigfit": {
      "command": "npx",
      "args": ["-y", "@reneturcios/rigfit", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/rigfit
docker run --rm ghcr.io/cloudcorprecords/rigfit check_compatibility '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
rigfit check_compatibility '{"entity_a":"test entity a","entity_b":"test entity b"}'
rigfit recommend_gpu_by_context '{"resolution":"1080p","use_case":"gaming-aaa","budget_brl":1}'
rigfit --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `RIGFIT_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.entyrax.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so rigfit sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `rigfit error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
