---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -54.11
quant_composite_score: 22.94
market_cap: 129036302145.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.22
s5_sv_pct: 50.95
s5_dtc: 1.0
s5_pc_vol: 0.976
s5_em_5d_pct: 8.04
s5_div: -0.216
s5_wc_mat: 0.216
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: e8894c70fb9f920146db3c70e88370e085c1426f29b48ec818ac396541c63202
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.11 / 22.94 |
| Market Cap | $129.04B (Sweet Spot $2B-$80B: No) |
| Price | 396.92 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.327 / 0.842 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7020 / 0.8223 / 0.854 |
| Primary 0.45d Spread / OI / DTE | 8.72% / 138 / 50 |
| 25d Skew Norm / 5d Delta | 0.0528 / N/A |
| 25d Call Wing (Spread / OI) | 10.60% / 955.0 |
| 25d Put Wing (Spread / OI) | 7.48% / 173.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.26%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.22 | 50.95% | 1.0 | 0.9762 | 8.04% | -0.2163 | 0.216 |

### PRO Anomalies
- **[medium] `trending_stock_bullish`:** NET is trending bullish with a 4.9% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** NET price up 4.9% with lower than average volume (4.35M vs 5.90M average, 0.7x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** NET shows unusual volume drop: 2.00M vs 6.11M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
