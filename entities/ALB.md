---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -46.71
quant_composite_score: 26.64
market_cap: 9760594611.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 64.55
s5_dtc: 6.73
s5_pc_vol: 3.463
s5_em_5d_pct: 6.46
s5_div: -0.014
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4bd643610f4dd782f78c4c20fa013b70b961f9a094afd9f5a3ab17ee27d0df2b
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.71 / 26.64 |
| Market Cap | $9.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.190 / 0.620 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5408 / 0.4045 / 1.337 |
| Primary 0.45d Spread / OI / DTE | 19.29% / 372 / 50 |
| 25d Skew Norm / 5d Delta | -0.0290 / N/A |
| 25d Call Wing (Spread / OI) | 23.83% / 296.0 |
| 25d Put Wing (Spread / OI) | 40.26% / 916.0 |
| Risk Note |  | convexity_gate: spread 19.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (7.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 64.55% | 6.73 | 3.4629 | 6.46% | -0.0137 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $123.84 was 55% above ALB's recorded price of $79.56 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** ALB put/call volume ratio reached the 99th percentile of its 1-year range (3.46): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALB price down 2.5% with significantly lower volume (0 vs 2.24M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
