# Cipher & Row Freight Verification MCP (retired)

**This product is retired and no longer works.** Cipher & Row has ended its freight service, including the
carrier and broker lookups, trust scores and partner watchlist this MCP server offered. If you still have
`https://mcp.cipherandrow.com/mcp` in an MCP client, remove it. In Claude Code:

```bash
claude mcp remove cipher-row
```

There is no replacement for the freight lookups.

## What we make now: VERNOT

VERNOT signs the messages and tool calls AI agents send, so the other side can check who sent them and that
nothing changed on the way. It is a separate product, not a new version of this one.

| | |
| --- | --- |
| **VERNOT** | The free, open source protocol, SDKs and MCP server: [cipherandrowhq/vernot-protocol](https://github.com/cipherandrowhq/vernot-protocol) |
| **VERNOT Cloud** | The hosted service: limits and approvals for what your agents may do, a stop switch, and tamper-evident receipts: [cipherandrow.com](https://cipherandrow.com) |

To add the VERNOT MCP server to Claude Code (Node 20.19 or newer):

```bash
claude mcp add vernot -- npx -y @vernotprotocol/mcp@latest
```

It is also in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=dev.vernot) as
`dev.vernot/mcp`. Your keys stay on your machine.

## Old files

The freight tool schemas, client configs and guides are still in this repository's
[history](https://github.com/cipherandrowhq/cipherandrow-mcp/tree/845bccd4), under the [MIT License](./LICENSE).
They describe a service that no longer runs.

Questions: [sales@cipherandrow.com](mailto:sales@cipherandrow.com)
