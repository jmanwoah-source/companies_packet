---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -71.1
quant_composite_score: 14.45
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
s5_d30: -51.17
s5_sv_pct: 49.71
s5_dtc: 2.46
s5_pc_vol: 1.42
s5_em_5d_pct: 9.62
s5_div: -0.194
s5_wc_mat: 0.216
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 9c0077d2c0a99c8bc00351943628b9f026b8508ad5befe6afc555d2aedf6f4f1
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.10 / 14.45 |
| Market Cap | $124.84B (Sweet Spot $2B-$80B: No) |
| Price | 384.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.269 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7270 / 0.9057 / 0.803 |
| Primary 0.45d Spread / OI / DTE | 9.23% / 940 / 36 |
| 25d Skew Norm / 5d Delta | 0.0151 / -0.0355 |
| 25d Call Wing (Spread / OI) | 15.56% / 670.0 |
| 25d Put Wing (Spread / OI) | 16.63% / 1171.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -51.17 | 49.71% | 2.46 | 1.4198 | 9.62% | -0.1942 | 0.216 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NET surged to 143% of volume, well above its 20-day avg of 25%
- **[medium] `price_sentiment_divergence`:** NET price down 7.0% with significantly lower volume (0 vs 4.61M average, 0.0x), weak move that may not be sustainable
- **[high] `trending_stock_bearish`:** NET is trending bearish with a -7.0% price move and negative sentiment shift
<!-- STAGE5_END -->
