# WOWMAX DeFi MCP Server — Technical Architecture

**Version:** 1.1  
**Date:** June 2026  
**Status:** SCF Accelerator Submission  
**Author:** Almir Salimov

---

## 1. Overview

The WOWMAX DeFi MCP Server gives AI agents programmatic access to Stellar DeFi through a standardized Model Context Protocol interface. It wraps the WOWMAX aggregation engine (built under SCF #43 Build Award) and adds net-new integrations with Blend v2 and DeFindex.

### 1.1 Design Principles

- **Non-custodial.** The server never holds private keys. Write operations return unsigned transaction XDR with a human-readable preview. The user's wallet signs locally; the server optionally submits and tracks the signed transaction.
- **Thin wrapper for swaps/bridges.** Swap and bridge tools delegate to the WOWMAX aggregation API. No routing logic is duplicated. Not funded by this submission.
- **Net-new for yield protocols.** Blend v2 lending and DeFindex yield vault integrations are new protocol work funded by this submission.
- **MCP-native.** All tools follow the MCP specification, are auto-discoverable via JSON Schema, and work with any MCP client (Claude Desktop, Cursor, custom agents).

### 1.2 Scope Boundary: This Submission vs SCF #43

| Component | Funded By | This Server's Role |
|-----------|-----------|-------------------|
| Swap routing (SDEX, Soroswap, Phoenix, Aquarius) | SCF #43 Build Award | Calls WOWMAX API; does not implement routing |
| Bridge routing (Allbridge, Axelar, Near Intents) | SCF #43 Build Award | Calls WOWMAX API; does not implement bridge logic |
| MCP server framework, tool schemas, transports | **This submission** | Core deliverable |
| Blend v2 integration (Soroban contract calls) | **This submission** | Net-new protocol integration |
| DeFindex integration (API + Soroban calls) | **This submission** | Net-new protocol integration |
| Authentication, rate limiting, monitoring | **This submission** | Core deliverable |
| SDK, documentation, developer onboarding | **This submission** | Core deliverable |

### 1.3 System Context

```
┌──────────────────────────────────────────────────────────┐
│                    AI Agent Layer                         │
│  Claude Desktop │ Cursor │ LangChain │ Custom Agents      │
└──────────┬───────────────────────────────────────────────┘
           │ MCP Protocol (stdio / Streamable HTTP)
           ▼
┌──────────────────────────────────────────────────────────┐
│              WOWMAX DeFi MCP Server                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────────────┐    │
│  │ Quote &    │ │ Yield      │ │ Market Data &      │    │
│  │ Build Tools│ │ Tools      │ │ Portfolio Tools     │    │
│  └─────┬──────┘ └─────┬──────┘ └──────────┬─────────┘    │
│        │              │                   │              │
│  ┌─────▼──────┐ ┌─────▼──────┐  ┌────────▼─────────┐    │
│  │ WOWMAX API │ │ Direct     │  │ Horizon API      │    │
│  │ (SCF #43)  │ │ Soroban    │  │                   │    │
│  │            │ │ RPC        │  │                   │    │
│  └────────────┘ └────────────┘  └───────────────────┘    │
│                                                          │
│  Returns: unsigned XDR + human-readable preview          │
│  Never: holds keys, signs transactions, manages custody  │
└──────────────────────────────────────────────────────────┘
           │
           ▼  User signs locally (Freighter, xBull, etc.)
           │
           ▼  Server submits signed tx (optional)
```

---

## 2. MCP Server Architecture

### 2.1 Technology Stack

| Component | Technology |
|-----------|------------|
| Runtime | Node.js 20+ / TypeScript 5.x |
| MCP SDK | @modelcontextprotocol/sdk (official) |
| Transports | stdio (local), Streamable HTTP (remote) |
| Stellar SDK | @stellar/stellar-sdk (Horizon + Soroban RPC) |
| Auth | API key (server-to-server), OAuth session tokens (agent sessions) |
| Caching | Token metadata + market snapshots (TTL-based); quotes never cached |
| Monitoring | Grafana + Prometheus |

### 2.2 Transport Architecture

**stdio transport** — for local agents (Claude Desktop, Cursor):
```
Agent Process ←─ stdio ─→ MCP Server Process
                           Auth: local config secret
```

**Streamable HTTP transport** — for remote/cloud agents:
```
Agent ←─ HTTPS ─→ Cloudflare Worker ──→ MCP Server (origin)
                  (rate limiting,
                   API key / OAuth validation)
```

Legacy SSE transport supported for backward compatibility with older MCP clients but not the primary path.

### 2.3 Tool Categories

Tools are divided into **read-only** (no transaction) and **write** (returns unsigned XDR):

**Read-only tools (no signing required):**

| Tool | Data Source | Description |
|------|------------|-------------|
| `getSwapQuote` | WOWMAX API (SCF #43) | Best route across SDEX/Soroswap/Phoenix/Aquarius with price impact |
| `getBridgeQuote` | WOWMAX API (SCF #43) | Ranked bridge options (Allbridge, Axelar, Near Intents) |
| `getBridgeStatus` | WOWMAX API | Track cross-chain transfer progress |
| `getPrice` | WOWMAX API + Horizon | Aggregated best price across DEXs |
| `getTokenList` | Horizon | Token metadata, trustline status |
| `getLiquidityDepth` | WOWMAX API | Available liquidity per DEX |
| `getOrderbook` | Horizon | SDEX orderbook snapshot |
| `getPositions` | Horizon + Soroban RPC | Token balances + DeFi positions |
| `getPortfolioSummary` | Horizon + WOWMAX pipeline | Balances, activity summary, and estimated PnL where reliable data is available |
| `getTransactionHistory` | Horizon | Recent activity with swap detection |
| `getBlendPools` | Soroban RPC simulation | Pool list with APYs, utilization |
| `getBlendRates` | Soroban RPC simulation | Best supply/borrow rates per token |
| `getBlendPositions` | Soroban RPC simulation | Active positions with health factor |
| `getVaults` | DeFindex API + Soroban | Vault list with performance metrics |
| `getVaultPositions` | Soroban RPC | Active allocations with PnL |
| `compareYield` | Blend + DeFindex combined | Data comparison across yield sources |
| `getAccountInfo` | Horizon | Balances, sequence, trustlines, signers, XLM reserve |

Portfolio PnL is treated as an estimate unless cost basis, transfers, bridge flows, LP/vault positions, and pricing snapshots are available. Responses disclose the confidence level and methodology.

**Write tools (return unsigned XDR + preview, never sign):**

| Tool | Returns | Description |
|------|---------|-------------|
| `buildSwapTransaction` | Unsigned XDR + preview | Swap via WOWMAX aggregator |
| `prepareBridgeTransfer` | Unsigned source-chain transaction payload + preview | Initiate bridge transfer; Stellar legs return XDR, non-Stellar legs return provider-specific transaction payloads |
| `buildBlendSupply` | Unsigned XDR + preview | Supply to Blend pool |
| `buildBlendWithdraw` | Unsigned XDR + preview | Withdraw from Blend pool |
| `buildBlendBorrow` | Unsigned XDR + preview | Borrow from Blend pool |
| `buildVaultDeposit` | Unsigned XDR + preview | Deposit to DeFindex vault |
| `buildVaultWithdraw` | Unsigned XDR + preview | Withdraw from DeFindex vault |
| `submitSignedTransaction` | Tx hash + confirmation | Submit user-signed XDR |

### 2.4 Write Tool Flow (All Write Operations)

Every write tool follows the same non-custodial pattern:

```
1. Agent calls buildSwapTransaction(fromToken, toToken, amount, maxSlippage)

2. Server:
   a. Gets fresh quote from WOWMAX API (quotes are never cached)
   b. Builds Stellar transaction with correct operations and resource limits
   c. Simulates via Soroban RPC (for Soroban operations)
   d. Checks prerequisites: trustlines, XLM reserve, auth flags
   e. Attaches quoteId + expiresAt for staleness protection

3. Server returns to agent:
   {
     "unsignedXDR": "AAAA...",
     "preview": {
       "summary": "Swap 100 USDC → ~588 XLM via SDEX (2-hop: USDC→USDT→XLM)",
       "estimatedOutput": "588.42 XLM",
       "networkFee": "0.001 XLM",
       "priceImpact": "0.12%",
       "minOutput": "585.48 XLM (0.5% slippage)"
     },
     "quoteId": "q_abc123",
     "expiresAt": "2026-07-01T12:00:30Z",
     "requiresTrustline": false,
     "reserveDelta": "0 XLM"
   }

4. User reviews preview and signs XDR in their wallet (Freighter, xBull, etc.)

5. Agent calls submitSignedTransaction(signedXDR, quoteId)

6. Server submits to Stellar network, returns:
   { "txHash": "abc...", "status": "confirmed", "actualOutput": "588.15 XLM" }
```

The server never has access to the user's private key at any point in this flow.

### 2.5 Quote Lifecycle

```
getSwapQuote() → { quote, quoteId, expiresAt, simulationLedger }
                          │
                          ▼  (30-second validity window)
buildSwapTransaction(quoteId) → { unsignedXDR, preview }
                          │
                          ▼  (user reviews + signs)
submitSignedTransaction(signedXDR, quoteId)
                          │
                          ▼
                    { txHash, confirmation }
```

- Quotes expire after 30 seconds (configurable). Expired quotes return `QUOTE_EXPIRED`.
- Each quote has a `simulationLedger` — the ledger at which the simulation was valid.
- `buildSwapTransaction` verifies the quote is still within slippage tolerance before building.
- Executable quotes are never cached. Only token metadata and market snapshots use TTL-based caching.

---

## 3. Swap & Bridge Tools (WOWMAX API Dependency)

### 3.1 Swap Tools

These tools call the WOWMAX aggregation API. The routing engine — a modified A* path-finder over a liquidity graph (nodes = tokens, edges = pools, weights = pricing curve + fee + resource cost at swap size) — is built and maintained under SCF #43. This submission does not implement or fund any routing logic.

**getSwapQuote** returns:
```json
{
  "route": [
    {"from": "USDC", "to": "USDT", "dex": "sdex", "amountIn": "100", "amountOut": "99.96"},
    {"from": "USDT", "to": "XLM", "dex": "sdex", "amountIn": "99.96", "amountOut": "588.42"}
  ],
  "routeType": "classic",
  "estimatedOutput": "588.42",
  "priceImpact": "0.12%",
  "networkFee": { "inclusionFee": "100", "resourceFee": "45230", "estimatedTotal": "0.0046 XLM" },
  "savingsVsDirect": "2.1 XLM vs best single-DEX",
  "quoteId": "q_abc123",
  "expiresAt": "2026-07-01T12:00:30Z",
  "simulationLedger": 52841023
}
```

**Route type handling in v1:** Routes are separated by execution family — Classic PathPayment or Soroban contract invocation — to reduce execution complexity. The server selects the best-output supported execution family rather than building mixed-family transactions in v1. Future versions may support mixed-family transaction planning if Stellar tooling and protocol composition make this safe and efficient.

### 3.2 Bridge Tools

**getBridgeQuote** evaluates providers in parallel with normalized semantics:

| Field | Description |
|-------|-------------|
| `estimatedOutput` | Net amount after all fees on destination chain |
| `fees` | Broken down: bridge fee, relay fee, destination swap fee |
| `estimatedFinality` | Time until funds are spendable on destination |
| `refundPath` | How to recover funds if transfer fails |
| `destinationAsset` | Exact asset code + issuer on destination chain |

**prepareBridgeTransfer** returns an unsigned source-chain transaction payload. When Stellar is the source or destination execution leg, the payload is Stellar XDR; when another chain is involved, the payload is provider-specific and clearly labeled. The server does not promise atomic cross-chain execution — bridges are inherently multi-step. Status tracking via `getBridgeStatus` provides state transitions: `submitted → source_confirmed → bridging → destination_pending → completed` (or `failed` with recovery instructions).

### 3.3 Stellar-Specific Transaction Details

**Network fee terminology:** Stellar uses `inclusionFee` (base fee bid) and `resourceFee` (Soroban compute/storage/ledger). The server reports both separately plus an `estimatedTotal` in XLM.

**XLM reserve effects:** Before any operation that creates a trustline or sub-entry, the server reports `reserveDelta` — the additional XLM that will become non-spendable. The preview includes current available XLM and post-transaction available XLM.

**Asset authorization flags:** Before building transactions involving auth-required or auth-revocable assets, the server validates the asset flags and returns clear errors if the operation would fail due to authorization restrictions.

**Trustline handling:** For classic assets, the server checks trustlines and includes a `changeTrust` operation in the XDR if needed. For Soroban token contracts, the server checks contract-specific authorization and token balance storage.

---

## 4. Blend v2 Lending Integration (Net-New, Funded by This Submission)

### 4.1 Protocol Overview

Blend v2 is a permissionless lending/borrowing protocol on Soroban. Each pool is an independent Soroban contract. This integration uses Soroban RPC simulation and Blend SDK-compatible read flows for pool data, and builds unsigned Soroban transactions for writes.

### 4.2 Read Operations

Blend read tools use Soroban RPC simulation or Blend SDK-compatible read flows against pool contracts rather than relying on unsupported direct storage assumptions:

| Tool | Contract Method | Returns |
|------|----------------|---------|
| `getBlendPools` | Simulate `get_positions` + `get_reserve_config` per pool | Pool list: supply/borrow APY, utilization, collateral factors, backstop status |
| `getBlendRates` | Iterate pools supporting the token | Best supply/borrow APY with pool identification |
| `getBlendPositions` | Simulate `get_positions(user)` per pool | Positions with accrued interest, health factor, liquidation threshold |

**Rate model:** APYs are computed from on-chain pool state following Blend's official rate model, including base rate, slope, kink, jump slope, reserve factor, and emission rewards where applicable. The server follows the protocol rate model and discloses the assumptions used in off-chain presentation. Compounding assumptions and emission schedules are noted in the response.

**Health factor:** Computed as `weighted_collateral_value / weighted_liability_value` using the pool's collateral factors, liability factors, and oracle prices. The response includes the liquidation threshold so agents can assess risk.

**Risk disclosures:** Every Blend response includes: pool creator risk (permissionless pool creation), oracle dependency, liquidation risk at health factor < 1, backstop mechanism, and utilization spike risk (variable borrow rates).

### 4.3 Write Operations

| Tool | Flow |
|------|------|
| `buildBlendSupply` | Simulate supply → check trustline for receipt token → build unsigned XDR with correct Soroban resource limits → return with preview showing projected APY and reserve delta |
| `buildBlendWithdraw` | Simulate withdraw → verify available liquidity → build unsigned XDR → return with preview |
| `buildBlendBorrow` | Simulate borrow → verify collateral position + health factor post-borrow → build unsigned XDR → return with preview including health factor impact |

All writes follow the standard non-custodial flow: server returns unsigned XDR + preview, user signs in wallet, agent calls `submitSignedTransaction`.

### 4.4 Caching Strategy

- Pool list and configuration: 5-minute TTL
- APY calculations: 60-second TTL
- User positions: not cached (always fresh simulation)
- Quotes for write operations: never cached

---

## 5. DeFindex Yield Vault Integration (Net-New, Funded by This Submission)

### 5.1 Integration Architecture

DeFindex provides yield vault infrastructure on Soroban. The integration uses the DeFindex API for vault discovery and metadata, and direct Soroban RPC for on-chain state and transaction building.

### 5.2 Read Operations

| Tool | Source | Returns |
|------|--------|---------|
| `getVaults` | DeFindex API + Soroban simulation | Vault list: strategy description, TVL, underlying assets, deposit/withdraw status |
| `getVaultPerformance` | DeFindex API + computed | Historical returns (7d/30d/90d) with methodology disclosed, max drawdown, risk metrics |
| `getVaultPositions` | Soroban RPC | Active allocations with current value, cost basis, unrealized PnL |

**Performance metrics:** APY and return calculations are sourced from DeFindex's published data where available, or computed from on-chain vault share price history. The computation methodology (time-weighted, money-weighted), data windows, and update frequency are disclosed in each response.

**Risk scoring:** Deterministic and transparent — based on protocol audit status, vault age, TVL, historical drawdown, and liquidity depth. Presented as data points, not as investment recommendations.

### 5.3 compareYield

`compareYield` aggregates yield data across both Blend pools and DeFindex vaults. It returns a sorted data comparison — not a recommendation. Each entry includes risk factors and disclaimers. The tool explicitly states it does not constitute investment advice.

### 5.4 Write Operations

| Tool | Flow |
|------|------|
| `buildVaultDeposit` | Simulate deposit → check Soroban authorization (not EVM-style approval) → build unsigned XDR → preview with projected position |
| `buildVaultWithdraw` | Simulate withdrawal → verify available shares → build unsigned XDR → preview with expected output |

Soroban authorization model: DeFindex vault contracts use Soroban's native `require_auth` pattern. The server builds the transaction with the required authorization context; the user's wallet signs the full transaction and authorizes the contract invocation.

---

## 6. Security Model

### 6.1 Non-Custodial Architecture

- The server never holds, generates, or has access to private keys
- All write operations return unsigned XDR — the user's wallet handles signing
- The server can submit pre-signed transactions but cannot modify them after signing
- No delegation, session keys, or managed signing in v1

### 6.2 Transaction Safety

| Mechanism | Description |
|-----------|-------------|
| **Transaction preview** | Every write tool returns a human-readable summary before the user signs |
| **Quote expiry** | Quotes expire after 30 seconds; stale quotes are rejected |
| **Slippage protection** | `minOutput` enforced in transaction; tx fails on-chain if slippage exceeds limit |
| **Simulation-first** | All Soroban transactions are simulated before building; failures caught pre-sign |
| **Reserve warnings** | XLM reserve impact shown in preview; warns if available balance would drop below safety threshold |
| **Asset validation** | Auth-required/auth-revocable flags checked; suspicious or unknown tokens flagged |

### 6.3 Agent Safety

| Mechanism | Description |
|-----------|-------------|
| **Dry-run mode** | Agents can simulate any operation without execution |
| **Deterministic previews** | Write tool responses are deterministic given the same inputs and ledger state |
| **No chained writes** | Tools do not auto-chain write operations; each write requires separate user signing |
| **Error taxonomy** | Standardized errors: `QUOTE_EXPIRED`, `INSUFFICIENT_BALANCE`, `MISSING_TRUSTLINE`, `SIMULATION_FAILED`, `RESERVE_INSUFFICIENT`, `AUTH_REQUIRED`, `SLIPPAGE_EXCEEDED` |

### 6.4 Rate Limiting & Abuse Prevention

| Tier | Rate Limit | Write Tools |
|------|-----------|-------------|
| Free | 100 calls/hour | Quote + build only (no submit) |
| Pro | 10,000 calls/hour | Full access |

- Per-key rate limiting with `429 Too Many Requests` on breach
- Request logging with trace IDs: MCP request → quote → simulation → submission → confirmation
- Anomaly detection for unusual patterns (rapid repeated builds without submission)

---

## 7. Compliance & Disclaimers

### 7.1 Regulatory Position

- **Non-custodial execution only.** The server builds transactions; users sign and submit. No funds are held, managed, or directed by the server.
- **No investment advice.** `compareYield` and `getBlendRates` provide data comparisons, not recommendations. Responses include explicit disclaimers.
- **User-signed transactions.** Every on-chain action requires explicit user wallet approval. No automated trading, no delegation, no managed portfolios in v1.
- **Risk disclosures.** Lending, borrowing, and vault operations include protocol-specific risk factors in every response.

### 7.2 Post-Grant Roadmap Features

Features involving signal generation, copy-trading, and automated strategies are planned for post-grant development with appropriate compliance review:

| Feature | Status | Safety Model |
|---------|--------|-------------|
| Whale tracking / smart money flow | Post-grant, read-only | Data only, no actionable signals with buy/sell language |
| Copy-trading signals | Post-grant, read-only | Trader analytics without execution; no "follow" automation |
| Multi-step strategy simulation | Post-grant, simulation-only | Dry-run preview; each step requires separate user approval |

---

## 8. Testing Strategy

### 8.1 Multi-Layer Testing

| Layer | Approach |
|-------|----------|
| **Unit tests** | Tool logic, quote parsing, XDR construction, error handling |
| **Integration tests** | Soroban RPC simulation against Stellar testnet/futurenet (Blend, DeFindex contracts where deployed) |
| **Mainnet canary** | Small-amount validation of complete flows on mainnet before production release |
| **Professional user testing** | Structured sessions with external Stellar developers (Tranche #3) |

### 8.2 Testnet Usage

- Blend v2 and DeFindex contracts deployed on testnet/futurenet are used for integration testing of yield tools
- Swap and bridge tools tested via WOWMAX API's testnet endpoints where available
- Mainnet-only testing limited to canary validation with minimal amounts after testnet verification

---

## 9. Wallet Integration

### 9.1 Supported Wallets (via Stellar Wallets Kit)

Freighter, xBull, Albedo, Lobstr (WalletConnect), Hana.

### 9.2 Signing Model

For **local MCP clients** (stdio): The agent presents the preview to the user, triggers wallet popup via Stellar Wallets Kit, receives signed XDR, and calls `submitSignedTransaction`.

For **remote MCP clients** (Streamable HTTP): The server returns unsigned XDR. The client application is responsible for presenting the preview and obtaining the user's signature through its own UI. The server accepts the signed XDR via `submitSignedTransaction` and handles submission + tracking.

The server never triggers wallet popups directly in the remote transport case — that responsibility belongs to the client application.

---

## 10. Monitoring & Operations

### 10.1 Metrics

| Category | Metrics |
|----------|---------|
| MCP Server | Tool call rates, response times (p50/p95), error rates by type, active connections by transport |
| Swap/Bridge | Quote latency, build success rate, submission success rate, route type distribution |
| Blend/DeFindex | Simulation latency, operation success rates, pool/vault coverage |
| RPC Health | Horizon latency, Soroban RPC simulate latency vs submit latency, event indexing lag |
| Agent Adoption | Unique API keys, tool distribution, agent-initiated volume |

### 10.2 RPC Infrastructure

| Provider | Role | Failover |
|----------|------|----------|
| Stellar Horizon (SDF) | Primary reads | Multiple public endpoints with health checks |
| Soroban RPC | Simulation + submission | Primary + fallback provider; stale data flagged |
| WOWMAX API | Swap/bridge routing | Internal redundancy (SCF #43 infrastructure) |

Read consistency: if primary RPC returns stale data (ledger gap > 5), failover to secondary with `stale_data: true` flag in response.

---

## 11. Deployment

### 11.1 npm Package

Planned npm package: `@wowmax/defi-mcp`

```bash
# Planned package name after release
npm install -g @wowmax/defi-mcp

# Local (Claude Desktop)
wowmax-defi-mcp --transport stdio

# Remote
wowmax-defi-mcp --transport http --port 3001 --api-key YOUR_KEY
```

Claude Desktop configuration:
```json
{
  "mcpServers": {
    "wowmax-stellar": {
      "command": "wowmax-defi-mcp",
      "args": ["--transport", "stdio"]
    }
  }
}
```

### 11.2 Error Taxonomy

| Error Code | Description | Agent Action |
|------------|-------------|-------------|
| `QUOTE_EXPIRED` | Quote older than 30s | Re-fetch quote |
| `INSUFFICIENT_BALANCE` | Not enough tokens | Show balance to user |
| `MISSING_TRUSTLINE` | Trustline needed | Include in next build |
| `SIMULATION_FAILED` | Soroban simulation error | Show error details |
| `RESERVE_INSUFFICIENT` | XLM reserve too low | Show reserve delta |
| `AUTH_REQUIRED` | Asset requires authorization | Inform user |
| `SLIPPAGE_EXCEEDED` | Market moved beyond tolerance | Re-quote with wider slippage |
| `BRIDGE_TIMEOUT` | Bridge transfer stuck | Show recovery instructions |
| `RATE_LIMITED` | Too many requests | Retry after cooldown |

---

## 12. Integration with Stellar Building Blocks — Summary

| Building Block | Integration Type | Funding Source |
|----------------|-----------------|----------------|
| SDEX | Via WOWMAX API | SCF #43 |
| Soroswap | Via WOWMAX API | SCF #43 |
| Phoenix | Via WOWMAX API | SCF #43 |
| Aquarius | Via WOWMAX API | SCF #43 |
| Allbridge | Via WOWMAX API | SCF #43 |
| Axelar | Via WOWMAX API | SCF #43 |
| Near Intents | Via WOWMAX API (live) | Existing |
| Blend v2 | Direct Soroban RPC | **This submission** |
| DeFindex | DeFindex API + Soroban | **This submission** |
| Stellar Wallets Kit | Direct integration | **This submission** |

---

## 13. Development Timeline

| Week | Milestone | Tranche |
|------|-----------|---------|
| 0 | Approval → setup, CI/CD, RPC infrastructure | #0 (10%) |
| 1-4 | MCP framework + swap/bridge read/build tools + market data | #1 (20%) |
| 5-6 | Portfolio analytics + Blend v2 read tools | |
| 7-9 | Blend v2 write tools + DeFindex read/write tools | #2 (30%) |
| 10-11 | compareYield + authentication + monitoring | |
| 12-13 | SDK + documentation + testnet verification | #3 (40%) |
| 14-15 | Mainnet deployment + production hardening + professional user testing | |
| 16 | Fixes from user testing + v1.0 release | |

---

## Appendix A: Post-Grant Roadmap (v1.1+)

Features planned for post-grant development:
- **Smart money / whale tracking** — read-only data tools using WOWMAX's wallet tracking infrastructure
- **Copy-trading analytics** — trader performance data without execution automation
- **Strategy simulation** — multi-step dry-run previews (each step requires separate signing)
- **Public REST API** — read-only API for non-MCP integrations (wallets, bots, portfolio apps)

## Appendix B: Existing WOWMAX Stellar Code

Aggregation contracts: https://github.com/wowswap-io/wowmax-stellar-contracts
(Derivative of soroswap/aggregator, GPL-3.0. Adapters for Soroswap, Phoenix, Aquarius, CometDEX.)

## Appendix C: References

- MCP Specification: https://modelcontextprotocol.io
- MCP TypeScript SDK: https://github.com/modelcontextprotocol/typescript-sdk
- Blend v2 Documentation: https://docs.blend.capital/
- DeFindex Documentation: https://docs.defindex.io/
- Soroswap Routing API: https://api.soroswap.finance/docs
- Aquarius Documentation: https://docs.aqua.network/
- Stellar Wallets Kit: https://stellarwalletskit.dev/
