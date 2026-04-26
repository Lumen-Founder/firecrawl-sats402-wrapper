# TVP Update: Firecrawl SATS-402 Wrapper

The Firecrawl wrapper shows SATS-402 as a permissionless paid-delivery layer for a real API/MCP-style data provider.

What it proves:

- Firecrawl remains the upstream data producer.
- Real upstream mode uses a normal `FIRECRAWL_API_KEY`.
- No Firecrawl auth, billing, API key, rate-limit, or usage-limit bypass is attempted.
- SATS-402 encrypts the Firecrawl markdown before delivery.
- Local real-LND regtest creates a real hold invoice and pays a real merchant invoice.
- The bridge observes the Lightning preimage and settles the agent-side hold invoice with the same preimage.
- The agent decrypts locally.
- The receipt says `custody: false` and `credit_extended: false`.

Commands:

```bash
npm run demo:real
npm run firecrawl:demo:fixture
export FIRECRAWL_API_KEY=...
npm run firecrawl:demo -- --url https://tvp.fund/philosophy/
```

Public artifacts:

- Wrapper repo: https://github.com/Lumen-Founder/firecrawl-sats402-wrapper
- Firecrawl issue: https://github.com/firecrawl/firecrawl-mcp-server/issues/220
- Draft PR: https://github.com/firecrawl/firecrawl-mcp-server/pull/221
