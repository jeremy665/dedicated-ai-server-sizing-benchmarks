# December 2026 Bare-Metal & Dedicated AI GPU Server Benchmark

Full study and CC-BY-4.0 datasets: [Dedicated AI GPU Server Benchmark 2026](https://dedicatedaiserver.com/bare-metal-dedicated-ai-gpu-server-benchmark-2026/)

## Verified Capture Scope (2026-12-20)

- **40 verified server offers** across 6 providers (39 whole-server rentals + 1 complete assembled 4U hardware purchase) plus 1 verified colocation power tariff, compiled directly from 15 timestamped HTTP-200 captures with SHA-256 provenance receipts.
- **Providers covered:** FireVM (16 SKUs), Ucartz (9 SKUs), Vultr Metal API (8 catalog SKUs, availability explicitly qualified), Neysa (4 36-month reserved SKUs), Server Room (2 SKUs), Wiredzone (1 4U 4x RTX PRO 6000 purchase SKU), plus Columbia Colocation ($200/kW-month 12-month December tariff).
- **Ownership crossover:** Under the published December colocation tariff held constant, the 4-GPU purchase ($127,457) + $1,200/mo colocation crosses over the 4-GPU rental ($7,114.99/mo) in **month 22** (Server Edition vs Max-Q edition difference explicitly disclosed).

## Downloads & Live Query Endpoints

- Rate Cards CSV: `https://dedicatedaiserver.com/datasets/dedicated-gpu-server-rate-cards-2026-12.csv`
- TCO Crossover CSV: `https://dedicatedaiserver.com/datasets/bare-metal-vs-owned-server-tco-2026-12.csv`
- SHA-256 manifest: `https://dedicatedaiserver.com/datasets/manifest.json`
- REST API: `GET https://dedicatedaiserver.com/api/v1/dedicated-rate-cards?provider=FireVM`
- Remote MCP tool (`https://dedicatedaiserver.com/api/mcp`): `query_dedicated_gpu_rate_cards`
