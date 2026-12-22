---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.87
quant_composite_score: 11.56
market_cap: 15872796862.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.5
s5_sv_pct: 66.17
s5_dtc: 2.85
s5_pc_vol: 0.336
s5_em_5d_pct: 11.0
s5_div: 0.47
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 373537866e0dbd0d1bee6e54636235edb82868c0a8aaf75b571084584a167351
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.87 / 11.56 |
| Market Cap | $15.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 175.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 1.088 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8379 / 1.3147 / 0.637 |
| Primary 0.45d Spread / OI / DTE | 65.41% / 263 / 59 |
| 25d Skew Norm / 5d Delta | -0.0294 / -0.2929 |
| 25d Call Wing (Spread / OI) | 198.70% / 28.0 |
| 25d Put Wing (Spread / OI) | 120.38% / 36.0 |
| Risk Note |  | convexity_gate: spread 65.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.5 | 66.17% | 2.85 | 0.3362 | 11.0% | 0.4702 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 31% above SITM's recorded price of $176.80 (12 analysts)
- **[medium] `price_sentiment_divergence`:** SITM price up 13.9% with significantly lower volume (0 vs 1.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
