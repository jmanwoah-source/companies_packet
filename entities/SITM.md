---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -74.92
quant_composite_score: 12.54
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
s5_d30: 23.13
s5_sv_pct: 39.89
s5_dtc: 2.85
s5_pc_vol: 0.222
s5_em_5d_pct: 11.13
s5_div: 0.159
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
wiki_state_hash: 7ce3a29a947ba7acbc2f574fd1ae07b2efce26e762d039abec5500f1993acbeb
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.92 / 12.54 |
| Market Cap | $15.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 175.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.239 / 1.064 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8034 / 1.1597 / 0.693 |
| Primary 0.45d Spread / OI / DTE | 49.65% / 259 / 58 |
| 25d Skew Norm / 5d Delta | -0.0129 / -0.1846 |
| 25d Call Wing (Spread / OI) | 177.36% / 28.0 |
| 25d Put Wing (Spread / OI) | 131.38% / 36.0 |
| Risk Note |  | convexity_gate: spread 49.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.13 | 39.89% | 2.85 | 0.2222 | 11.13% | 0.1591 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 42% above SITM's recorded price of $163.00 (12 analysts)
- **[medium] `price_sentiment_divergence`:** SITM price down 5.4% with lower than average volume (964.71K vs 1.53M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SITM price up 13.9% with significantly lower volume (0 vs 1.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
