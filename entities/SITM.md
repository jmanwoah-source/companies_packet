---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.36
quant_composite_score: 9.82
market_cap: 12818277807.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.3
s5_sv_pct: 37.75
s5_dtc: 1.38
s5_pc_vol: 0.176
s5_em_5d_pct: 13.2
s5_div: 0.576
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 21ffd8d8933bb948b3c58c44593b01928b6683815dbe1d8d40862164f9aa7905
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.36 / 9.82 |
| Market Cap | $12.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 424.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.150 / 1.092 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8211 / 4.0617 / 0.202 |
| Primary 0.45d Spread / OI / DTE | 161.72% / 3 / 37 |
| 25d Skew Norm / 5d Delta | 0.2191 / N/A |
| 25d Call Wing (Spread / OI) | 194.63% / 3.0 |
| 25d Put Wing (Spread / OI) | 154.64% / 25.0 |
| Risk Note |  | convexity_gate: spread 161.7%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.3 | 37.75% | 1.38 | 0.1763 | 13.2% | 0.5756 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 74% above SITM's recorded price of $133.64 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SITM surged to 103% of volume, well above its 20-day avg of 26%
- **[medium] `sentiment_price_divergence`:** SITM sentiment reads bearish (-0.25) while the share price rose 3.8% on Dec 8
<!-- STAGE5_END -->
