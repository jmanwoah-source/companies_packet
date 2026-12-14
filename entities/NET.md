---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -66.04
quant_composite_score: 16.98
market_cap: 100593829922.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.45
s5_sv_pct: 36.57
s5_dtc: 2.46
s5_pc_vol: 1.159
s5_em_5d_pct: 9.9
s5_div: -0.148
s5_wc_mat: 0.216
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 861b6ca6250d2d937d8c36a506fda657b6fdccaafb246df2374789be542b4ea6
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.04 / 16.98 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 309.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.304 / 0.979 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7303 / 0.9586 / 0.762 |
| Primary 0.45d Spread / OI / DTE | 11.17% / 794 / 32 |
| 25d Skew Norm / 5d Delta | 0.0205 / -0.0258 |
| 25d Call Wing (Spread / OI) | 11.71% / 772.0 |
| 25d Put Wing (Spread / OI) | 15.51% / 2748.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.45 | 36.57% | 2.46 | 1.1591 | 9.9% | -0.1477 | 0.216 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** NET is trending bullish with a 5.9% price move and positive sentiment shift
- **[high] `volume_spike_anomaly`:** NET shows unusual volume spike: 21.11M vs 5.86M average (3.6x normal), indicating increased interest or potential news catalyst
- **[medium] `price_sentiment_divergence`:** NET price down 5.4% with significantly lower volume (0 vs 4.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
