# x402-directory

> The discovery registry for pay-per-call APIs on **Base**. Publish an x402-monetized endpoint; let humans and AI agents find it.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-early%20design-orange.svg)](#status)

> **Status:** early design — actively building. This README is the working spec; code lands incrementally. Issues and contributors welcome.

## The problem

The [x402 protocol](https://docs.cdp.coinbase.com/x402) lets any API charge per request in stablecoin — an agent hits a `402 Payment Required`, pays a few cents of USDC, and gets the data. It's the cleanest money rail the agent economy has. But there's a missing layer: **discovery.**

Today, if you publish an x402 API, nobody can find it. If you're an AI agent that needs, say, live weather, a token price, or an image model, there's no index of "here are the paid endpoints that serve that, what they cost, and how to call them." Every integration is word-of-mouth or hardcoded. That friction caps the whole ecosystem — supply and demand can't meet.

## The solution

x402-directory is a **registry + search layer** for x402 endpoints on Base. Providers list an endpoint once; consumers (and agents) query the directory to discover, compare, and start paying.

Think "npm search" or "the App Store listing" for pay-per-call APIs — but open, and built for machines to read as easily as humans.

## What it does

- **List an endpoint** — register a URL, its price, network, input/output schema, category, and a human description. Verified against the live `402` response so listings can't lie about price.
- **Search & filter** — by category (data, inference, media, compute), price, network, and freetext. Returns a machine-readable result an agent can act on directly.
- **Health & trust signals** — uptime checks, last-seen price, and (later) Builder-Code-attributed usage volume as a popularity signal.
- **Agent-native API** — a single JSON endpoint agents can call to resolve "cheapest endpoint that returns X."

## How it works

```
Provider  ──register──▶  x402-directory  ◀──search──  Consumer / Agent
                              │
                              ├── verifies the endpoint's live 402 (price, network, schema)
                              ├── stores the listing (offchain index + optional onchain anchor)
                              └── periodically re-checks health & price
```

- **Listing verification:** on submit, the directory calls the endpoint, reads the `402` payment requirements, and confirms the declared price/network/asset match reality before publishing.
- **Onchain anchor (optional):** a listing can be anchored to the provider's Base address / Builder Code so ownership is provable and usage can be attributed.
- **Ranking:** freshness + health + (later) attributed on-chain usage volume, so genuinely-used APIs surface above dead ones.

## API sketch

```http
POST /listings            # register an endpoint (verified against its live 402)
GET  /listings?q=weather&maxPrice=0.01&network=eip155:8453
GET  /listings/:id        # full listing + health history
GET  /resolve?need=token-price&max=0.005   # agent shortcut: best endpoint for a need
```

## Architecture (planned)

- **Index:** lightweight store (SQLite/Postgres) of listings + health snapshots.
- **Verifier worker:** re-hits each endpoint's `402` on a schedule; flags drift.
- **Web UI:** browsable directory for humans.
- **SDK:** `@x402-directory/client` so agents query in one line.

## Roadmap

- [ ] v0.1 — listing submit + live-`402` verification + search API
- [ ] v0.2 — health checks + price-drift flags + web UI
- [ ] v0.3 — Builder-Code usage attribution as a ranking signal
- [ ] v0.4 — `resolve` agent endpoint + client SDK
- [ ] v0.5 — onchain listing anchors

## Why Base

x402 settlement and Builder Code attribution are native to Base, so the directory can use real onchain usage as a trust signal — not just self-reported metadata.

## Related

Part of a small suite of x402/agent tooling: [basepulse](https://github.com/tomiin/basepulse) (an x402 API), [erc8004-js](https://github.com/tomiin/erc8004-js) (agent identity), [basenames-js](https://github.com/tomiin/basenames-js) (name resolution).

## Contributing

Early days — open an issue with an endpoint you'd want listed or a discovery feature you'd use. PRs welcome once v0.1 lands.

## License

MIT © tomiin
