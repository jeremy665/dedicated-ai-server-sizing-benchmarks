# Dedicated AI Server Hardware Sizing & Managed VM Benchmarks (2026)

Open engineering reference for sizing dedicated AI servers, estimating GPU VRAM and KV-cache concurrency overhead, and comparing bare-metal DIY operational toil against single-tenant managed private AI Linux VM Hubs.

[Remote MCP server](#remote-mcp-server) · [Client setup](#mcp-client-setup) · [Tool arguments](#mcp-tools) · [A2A and REST](#a2a-and-rest)

- Interactive Browser Sizing Calculator (PDF & DOCX Spec Export): [Dedicated AI Server Sizing Calculator](https://dedicatedaiserver.com/dedicated-ai-server-sizing-calculator/)
- December 2026 Verified Bare-Metal GPU Rate-Card & Owned TCO Study (40 SKUs, CC-BY-4.0): [Dedicated AI GPU Server Benchmark 2026](https://dedicatedaiserver.com/bare-metal-dedicated-ai-gpu-server-benchmark-2026/)
- Managed Single-Tenant Architecture: [Private AI VM Hub Blueprint](https://dedicatedaiserver.com/single-tenant-ai-vm-hub/)
- Compute Topology Selection: [Dedicated GPU Server vs CPU AI Agent VM](https://dedicatedaiserver.com/dedicated-gpu-server-vs-cpu-agent-vm/)
- Operational Cost Analysis: [Managed Dedicated AI Server vs Bare-Metal Infrastructure](https://dedicatedaiserver.com/managed-ai-server-vs-bare-metal/)

## Remote MCP server

Size a server for a workload, filter hardware by available VRAM or look up isolation controls.

- **Streamable HTTP** at `https://dedicatedaiserver.com/api/mcp`. No API key, account or authorization header is required.
- **Official MCP Registry** [`com.dedicatedaiserver/sizing`](https://registry.modelcontextprotocol.io/v0.1/servers/com.dedicatedaiserver%2Fsizing/versions/latest)
- **Glama connector** [Dedicated AI Server Sizing MCP](https://glama.ai/mcp/connectors/com.dedicatedaiserver/sizing)

### Quick test with curl

List the 4 tools and their input schemas in `result.tools`.

```bash
curl -fsS 'https://dedicatedaiserver.com/api/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

How much memory would a mid-size inference workload need for 24 concurrent sessions?

```bash
curl -fsS 'https://dedicatedaiserver.com/api/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "size_dedicated_ai_server",
      "arguments": {
        "workload": "inference",
        "computeMode": "local_mid",
        "concurrentWorkers": 24,
        "compliance": "soc2",
        "devopsHoursPerWeek": 6,
        "horizonMonths": 24,
        "engineerRateUsd": 90
      }
    }
  }'
```

Under `result.structuredContent`, the estimate is 102 GB (`result.spec.requiredVramGb`). The selected server provides 160 GB (`result.spec.vramGb`).

## MCP client setup

Choose one setup. If the file already has servers, merge the new entry into the existing object.

### Claude Desktop

In **Settings > Connectors**, add a custom connector with the URL `https://dedicatedaiserver.com/api/mcp`.

For a file-based setup, make sure Node.js 22 and `npx` are on your PATH. Merge this into `claude_desktop_config.json` and restart Claude Desktop. The `mcp-remote` bridge connects over Streamable HTTP.

```json
{
  "mcpServers": {
    "server-sizing": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@0.19.0",
        "https://dedicatedaiserver.com/api/mcp",
        "--transport",
        "http-only"
      ]
    }
  }
}
```

### Cursor

Save this in `.cursor/mcp.json` for the project and enable `server-sizing` in MCP settings.

```json
{
  "mcpServers": {
    "server-sizing": {
      "url": "https://dedicatedaiserver.com/api/mcp"
    }
  }
}
```

### VS Code

For Copilot, add this to the workspace-root `.mcp.json` when workspace configuration is enabled, or to the user `mcp-config.json`.

```json
{
  "mcpServers": {
    "server-sizing": {
      "type": "http",
      "url": "https://dedicatedaiserver.com/api/mcp"
    }
  }
}
```

For editor-managed servers in `.vscode/mcp.json`, use the `servers` key.

```json
{
  "servers": {
    "server-sizing": {
      "type": "http",
      "url": "https://dedicatedaiserver.com/api/mcp"
    }
  }
}
```

### Generic Streamable HTTP client

Clients that accept an MCP Registry remote object can use this JSON. In a URL-based client, select Streamable HTTP and paste the `url` value.

```json
{
  "type": "streamable-http",
  "url": "https://dedicatedaiserver.com/api/mcp"
}
```

## MCP tools

The live `tools/list` response marks every argument as optional and disallows extra keys. Numeric bounds are inclusive.

### `size_dedicated_ai_server`

Estimate vCPU, RAM, VRAM, storage, network capacity and operating effort. Use `engineerRateUsd` for the hourly cost of engineering time.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `workload` | `string` | `agents`, `inference`, `finetune`, `rag` |
| `computeMode` | `string` | `cpu_vm`, `local_small`, `local_mid`, `local_frontier` |
| `concurrentWorkers` | `integer` | 1 to 128 |
| `compliance` | `string` | `standard`, `soc2`, `hipaa`, `airgapped` |
| `devopsHoursPerWeek` | `integer` | 2 to 40 |
| `horizonMonths` | `integer` | `12`, `24`, `36` |
| `engineerRateUsd` | `number` | 25 to 400 |

### `compare_gpu_server_tiers`

Return CPU and GPU configurations with at least the requested VRAM in GB.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `minVramGb` | `number` | 0 to 1024 |

### `get_compliance_controls`

Look up isolation controls, setup effort and storage overhead for a compliance tier.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `compliance` | `string` | `standard`, `soc2`, `hipaa`, `airgapped` |

### `query_dedicated_gpu_rate_cards`

Filter 40 December 20, 2026 HTTP-200 verified bare-metal, cloud-metal, and owned dedicated AI GPU server offers across six providers (FireVM, Ucartz, Vultr, Neysa, Server Room, Wiredzone) plus colocation TCO crossover models.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `provider` | `string` | `FireVM`, `Ucartz`, `Vultr`, `Neysa`, `Server Room`, `Wiredzone` |
| `gpu` | `string` | Substring match (e.g., `H100`, `H200`, `L40S`, `RTX PRO 6000`, `A100`, `MI355X`) |
| `deploymentType` | `string` | `bare-metal`, `cloud-metal`, `owned` |

## A2A and REST

**A2A v0.3.0** supports synchronous `message/send` over JSON-RPC at `POST https://dedicatedaiserver.com/api/a2a`.
Read the [agent card](https://dedicatedaiserver.com/.well-known/agent-card.json) for skill IDs and input modes.
For example, use `size-dedicated-ai-server` as the `skill` in a message data part.

**REST** uses `https://dedicatedaiserver.com` as its base URL. The [OpenAPI 3.1.1 specification](https://dedicatedaiserver.com/openapi.json) lists request schemas and responses.

| Method and path | Purpose | Query parameters or body |
| --- | --- | --- |
| `GET /api/v1/size-server` | Calculate a server specification | `workload`, `computeMode`, `concurrentWorkers`, `compliance`, `devopsHoursPerWeek`, `horizonMonths` |
| `POST /api/v1/size-server` | Calculate a server specification | JSON body with the `size_dedicated_ai_server` fields |
| `GET /api/v1/gpu-tiers` | Filter hardware tiers | `minVramGb` |
| `GET /api/v1/dedicated-rate-cards` | Filter Dec 2026 verified GPU server offers | `provider`, `gpu`, `deploymentType` |
| `GET /api/v1/presets` | List sizing examples | None |

The POST body accepts `engineerRateUsd`. The GET query accepts the six inputs listed in the table.

[Show servers with at least 48 GB of VRAM](https://dedicatedaiserver.com/api/v1/gpu-tiers?minVramGb=48)

## 1. VRAM & KV-Cache Sizing Equations

When self-hosting open-weight LLMs with vLLM or SGLang, model weights are only part of GPU memory usage:

```text
Required VRAM (GB) = ceil((ModelWeightsGB * OptimizerFactor + KV_Cache_GB) * 1.22)
KV_Cache_GB        = (ConcurrentStreams * ContextTokensK * KV_MB_Per_1K) / 1024
```

| Target Workload | Recommended Compute Plane | Minimum vCPU / ECC RAM | NVMe RAID-1 Floor |
| --- | --- | --- | --- |
| 24/7 Autonomous Agent Fleet (Zero-Retention APIs) | Dedicated CPU-Only EPYC Linux VM | 16-32 vCPU / 64-128 GB RAM | 1.0 - 2.0 TB Gen4 |
| Private RAG, Local OCR & 8B-14B Embeddings | 1x NVIDIA L4 24 GB VRAM | 16-24 vCPU / 64-128 GB RAM | 1.5 - 3.0 TB Gen4 |
| Private 32B-70B Quantized Inference (AWQ/FP8) | 1x NVIDIA L40S 48 GB or 1x H100 80 GB | 24-32 vCPU / 128-192 GB RAM | 2.0 TB Gen4 |
| Frontier 70B+ FP8 / Air-Gapped Legal / Fine-Tuning | 2x to 4x H100 80 GB NVLink | 48-64 vCPU / 256-512 GB RAM | 4.0 - 8.0 TB Gen4/5 |

## 2. Bare-Metal DIY vs Managed Private AI VM Hub Effort

Raw hardware bills conceal the largest cost of private AI infrastructure: initial Linux hardening, CUDA driver pinning, firewall egress rules, watchdog supervision, and ongoing weekly maintenance.

- Bare-metal DIY setup typically absorbs **42 to 110 engineering hours** (3 to 8 weeks calendar lead time).
- Ongoing patching, zombie browser cleanup, and backup drills consume **450 to 1,200 hours per year**.
- Moving to a [Managed Single-Tenant Private AI VM Hub](https://dedicatedaiserver.com/single-tenant-ai-vm-hub/) compresses deployment to **2 to 5 business days** while preserving isolated Linux kernels, LUKS2 NVMe encryption, WireGuard private mesh access, and 100% portable code ownership.

## 3. Compliance & Isolation Reference Matrix

See the complete five-layer compliance blueprint in [Dedicated AI Server Security, SOC 2 & HIPAA Isolation](https://dedicatedaiserver.com/dedicated-ai-server-security-compliance/).

- **Standard Private Isolation:** Single-tenant kernel, dedicated static IP, WireGuard VPN, daily encrypted NVMe snapshots.
- **SOC 2 Type II Ready:** Append-only JSONL action logs, default-deny egress firewall, SSH certificate authority, staged patching.
- **HIPAA / Healthcare BAA:** LUKS2 AES-256 NVMe encryption, pre-egress PHI redaction proxy, 6-year encrypted audit archive.
- **Air-Gapped Legal & Finance:** Default-deny outbound network, 100% local open weights and vector indexes, per-matter filesystem walls.

## 4. Industry Architecture Blueprints

- [Dedicated AI Server for Digital & Automation Agencies](https://dedicatedaiserver.com/dedicated-ai-server-for-agencies/)
- [Dedicated AI Server for B2B SaaS Engineering Teams](https://dedicatedaiserver.com/dedicated-ai-server-for-saas-teams/)
- [Dedicated AI Server for Finance, Audit & Accounting](https://dedicatedaiserver.com/dedicated-ai-server-for-finance/)
- [Dedicated AI Server for Healthcare & HIPAA Workloads](https://dedicatedaiserver.com/dedicated-ai-server-for-healthcare/)
- [Dedicated AI Server for Law Firms & Privileged Files](https://dedicatedaiserver.com/dedicated-ai-server-for-legal/)
- [Dedicated AI Server for Logistics & Supply Chain Ops](https://dedicatedaiserver.com/dedicated-ai-server-for-logistics/)
- [Dedicated AI Server for Software & Code Agent Teams](https://dedicatedaiserver.com/dedicated-ai-server-for-dev-teams/)

## 5. Open-Source MIT Sizing CLI

Install the zero-dependency JavaScript sizing library and CLI:

```bash
npx dedicated-ai-server-sizing --workload agents --workers 16 --compliance soc2
```

Published under the MIT License for transparent hardware verification. Interactive web calculator and PDF/DOCX exports live at [dedicatedaiserver.com](https://dedicatedaiserver.com/).
