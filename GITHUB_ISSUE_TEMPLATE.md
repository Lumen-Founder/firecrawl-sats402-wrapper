# Permissionless SATS-402 wrapper for Firecrawl MCP/API responses

This is an unofficial permissionless wrapper proof for Firecrawl MCP/API responses.

It does not bypass Firecrawl auth, Firecrawl billing, Firecrawl API keys, Firecrawl rate limits, or Firecrawl usage limits. In real upstream mode it uses a normal `FIRECRAWL_API_KEY` and calls:

```bash
npm run firecrawl:demo -- --url https://tvp.fund/philosophy/
```

The upstream Firecrawl request is:

```http
POST https://api.firecrawl.dev/v2/scrape
Authorization: Bearer <FIRECRAWL_API_KEY>
Content-Type: application/json

{
  "url": "https://tvp.fund/philosophy/",
  "formats": ["markdown"],
  "onlyMainContent": true
}
```

The proof demonstrates Bitcoin-native paid delivery for Firecrawl MCP/API responses:

- Firecrawl produces markdown.
- SATS-402 encrypts the Firecrawl response before delivery.
- A local real-LND regtest path creates a real hold invoice.
- The bridge pays a real merchant invoice.
- The bridge observes a real Lightning preimage.
- The agent-side hold invoice is settled with the same preimage.
- The agent decrypts the response locally.
- The receipt reports `custody: false` and `credit_extended: false`.

Standalone wrapper repo:

https://github.com/Lumen-Founder/firecrawl-sats402-wrapper

Would Firecrawl maintainers be open to an optional MCP monetization adapter or example showing how Firecrawl MCP/API responses can be delivered through an external SATS-402 paid-delivery layer?

Happy to move, rename, or reduce the example to fit your preferred docs/examples structure.
