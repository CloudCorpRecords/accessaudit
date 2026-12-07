# accessaudit

Web accessibility audits (WCAG 2.2 AA, RGAA) of public pages, plus an EAA scope checker. accessaudit is a local forwarding client for the hosted MCP service at euroa11y.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`scan_page`** — Use this when a user asks to audit, check or test the accessibility of a website or web page (WCAG, a11y, RGAA, ADA or European Accessibility Act checks), for example their home page, a product page, the cart or a form. Required: `url`.
- **`check_eaa_scope`** — Use this when a user asks whether the European Accessibility Act (EAA, Directive (EU) 2019/882, « acte européen sur l'accessibilité ») applies to their business or website, for example an online shop, a bank or a transport operator. Required: `sector`, `sells_to_eu_consumers`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/accessaudit mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "accessaudit": {
      "command": "npx",
      "args": ["-y", "@reneturcios/accessaudit", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/accessaudit
docker run --rm ghcr.io/cloudcorprecords/accessaudit scan_page '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
accessaudit scan_page '{"url":"example.com"}'
accessaudit check_eaa_scope '{"sector":"e_commerce","sells_to_eu_consumers":true}'
accessaudit --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `ACCESSAUDIT_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://euroa11y.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so accessaudit sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `accessaudit error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 2 tools.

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
