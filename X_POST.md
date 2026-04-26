Unofficial proof: Firecrawl responses can be wrapped in SATS-402 Bitcoin-native paid delivery.

Firecrawl still uses normal auth, API keys, billing, rate limits, and usage limits.

The proof uses local real-LND regtest:
- real hold invoice
- real merchant invoice payment
- real Lightning preimage observed
- same preimage unlocks encrypted response locally
- custody: false
- credit_extended: false

Demo:
`npm run firecrawl:demo -- --url https://tvp.fund/philosophy/`

Standalone repo:
https://github.com/Lumen-Founder/firecrawl-sats402-wrapper
