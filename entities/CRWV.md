---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -88.89
quant_composite_score: 5.56
market_cap: 22662121664.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.93
s5_sv_pct: 53.28
s5_dtc: 1.49
s5_pc_vol: 1.037
s5_em_5d_pct: 14.85
s5_div: 0.147
s5_wc_mat: 0.704
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: b26a1f015229b826d6faa7581114acaa4df79d7ca4b32a56707edbb13ed11457
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -88.89 / 5.56 |
| Market Cap | $22.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.75 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.043 / 1.246 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0674 / 1.3055 / 0.818 |
| Primary 0.45d Spread / OI / DTE | 10.39% / 3103 / 32 |
| 25d Skew Norm / 5d Delta | 0.1256 / 0.0222 |
| 25d Call Wing (Spread / OI) | 2.93% / 9283.0 |
| 25d Put Wing (Spread / OI) | 10.53% / 3167.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.65%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 85% / -15.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Severe fundamental turnaround: AltmanZ 0.04 is likely a reporting artifact or temporary due to massive growth phase; actual metrics show fortress demand, $133B backlog, and rising margins. High squeeze risk. |
| Tribunal Summary | PUT thesis is fundamentally broken. Despite low AltmanZ, the 10-K and transcript reveal a hyper-growth monopoly with $133B backlog, rising margins, and sold-out capacity through 2027. This is a classic short-squeeze setup, not a distress play. The 'distress' metrics are misleading for a high-growth infra provider. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.93 | 53.28% | 1.49 | 1.0372 | 14.85% | 0.147 | 0.704 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $108.10 was 165% above CRWV's recorded price of $40.75 (41 analysts)
- **[medium] `options_pc_ratio_extreme`:** CRWV put/call volume ratio reached the 95th percentile of its 1-year range (1.34): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** CRWV price down 6.4% with lower than average volume (42.42M vs 57.71M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prices $3 Billion Stock-and-Warrant Offering at $60 as Jane Street Takes the Deal *(sent=0.13333333333333333)*
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
<!-- STAGE5_END -->
