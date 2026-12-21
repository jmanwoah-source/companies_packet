---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -59.43
quant_composite_score: 20.29
market_cap: 121828968630.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.94
s5_sv_pct: 48.54
s5_dtc: 2.46
s5_pc_vol: 1.08
s5_em_5d_pct: 9.14
s5_div: -0.13
s5_wc_mat: 0.216
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 55f30cf4e5c8e19e67d5695fcad94b9e61e9c3fb88f370be78cbea2429d16ed2
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.43 / 20.29 |
| Market Cap | $121.83B (Sweet Spot $2B-$80B: No) |
| Price | 374.75 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.324 / 0.906 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6710 / 0.9805 / 0.684 |
| Primary 0.45d Spread / OI / DTE | 8.14% / 115 / 60 |
| 25d Skew Norm / 5d Delta | 0.0507 / -0.0333 |
| 25d Call Wing (Spread / OI) | 10.95% / 318.0 |
| 25d Put Wing (Spread / OI) | 3.71% / 207.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.94 | 48.54% | 2.46 | 1.0802 | 9.14% | -0.13 | 0.216 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** NET is trending bullish with a 5.6% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** NET price up 5.0% with lower than average volume (4.56M vs 6.92M average, 0.7x), weak move that may not be sustainable
- **[high] `analyst_rating_acceleration`:** 10 analyst rating actions on NET in the last 7 days (1 upgrade, 0 downgrades)
<!-- STAGE5_END -->
