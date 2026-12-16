---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 44.39
quant_composite_score: 72.2
market_cap: 167936500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -21.36
s5_sv_pct: 39.04
s5_dtc: 3.29
s5_pc_vol: 1.784
s5_em_5d_pct: 11.27
s5_div: 0.071
s5_wc_mat: null
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 3702070f3667d54c2167b6c75358d80c41c1255b662f21ad43751a568fa4cf4c
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.39 / 72.20 |
| Market Cap | $167.94B (Sweet Spot $2B-$80B: No) |
| Price | 156.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.724 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8176 / 1.0687 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 1.63% / 2546 / 30 |
| 25d Skew Norm / 5d Delta | 0.0665 / -0.0436 |
| 25d Call Wing (Spread / OI) | 2.47% / 7473.0 |
| 25d Put Wing (Spread / OI) | 2.12% / 2064.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.87%), QTUM (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.36 | 39.04% | 3.29 | 1.7844 | 11.27% | 0.0715 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.73 was 71% above ARM's recorded price of $156.44 (40 analysts)
- **[medium] `price_sentiment_divergence`:** ARM price up 3.0% with significantly lower volume (0 vs 5.41M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** ARM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
