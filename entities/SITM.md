---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.88
quant_composite_score: 9.56
market_cap: 13386838098.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.88
s5_sv_pct: 57.31
s5_dtc: 2.85
s5_pc_vol: 0.448
s5_em_5d_pct: 12.03
s5_div: 0.188
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a534405f9065e11df715688d7fef96e101ebaa71a77c198f6dfb28a298d7c4a1
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.88 / 9.56 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.169 / 1.124 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8296 / 4.0879 / 0.203 |
| Primary 0.45d Spread / OI / DTE | 30.11% / 82 / 31 |
| 25d Skew Norm / 5d Delta | -0.0876 / -0.0802 |
| 25d Call Wing (Spread / OI) | 176.68% / 16.0 |
| 25d Put Wing (Spread / OI) | 171.43% / 24.0 |
| Risk Note |  | convexity_gate: spread 30.1%; OI 82 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.88 | 57.31% | 2.85 | 0.4478 | 12.03% | 0.1877 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 65% above SITM's recorded price of $141.07 (12 analysts)
- **[medium] `options_skew_extreme`:** SITM 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** SITM price down 4.5% with lower than average volume (971.59K vs 1.80M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
