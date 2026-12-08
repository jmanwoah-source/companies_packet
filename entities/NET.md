---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -68.08
quant_composite_score: 15.96
market_cap: 124839338876.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.53
s5_sv_pct: 49.82
s5_dtc: 1.72
s5_pc_vol: 1.531
s5_em_5d_pct: 9.97
s5_div: 0.044
s5_wc_mat: 0.216
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 8b403005d2fe6af7e40c4eb47ca5c51f049f39fb8d4a8e2ba07e88667a7febf3
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.08 / 15.96 |
| Market Cap | $124.84B (Sweet Spot $2B-$80B: No) |
| Price | 384.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.261 / 0.967 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7015 / 0.9001 / 0.779 |
| Primary 0.45d Spread / OI / DTE | 9.29% / 3346 / 38 |
| 25d Skew Norm / 5d Delta | 0.0373 / -0.0133 |
| 25d Call Wing (Spread / OI) | 7.34% / 1527.0 |
| 25d Put Wing (Spread / OI) | 10.18% / 416.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (2.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.53 | 49.82% | 1.72 | 1.531 | 9.97% | 0.0441 | 0.216 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** NET is trending bullish with a 6.1% price move and positive sentiment shift
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NET surged to 102% of volume, well above its 20-day avg of 25%
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bearish (-0.08) while the share price rose 3.8% on Dec 7
<!-- STAGE5_END -->
