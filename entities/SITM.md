---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -87.46
quant_composite_score: 6.27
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
s5_d30: -31.53
s5_sv_pct: 47.91
s5_dtc: 2.85
s5_pc_vol: 1.078
s5_em_5d_pct: 10.72
s5_div: 0.085
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a2fdfefdee7edb3be6ce1ea7d007548da44548515678ef89008cc096fb920085
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.46 / 6.27 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.091 / 1.241 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7508 / 4.0910 / 0.183 |
| Primary 0.45d Spread / OI / DTE | 77.83% / 162 / 30 |
| 25d Skew Norm / 5d Delta | 0.2040 / 0.0688 |
| 25d Call Wing (Spread / OI) | 84.66% / 4.0 |
| 25d Put Wing (Spread / OI) | 100.73% / 30.0 |
| Risk Note |  | convexity_gate: spread 77.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.53 | 47.91% | 2.85 | 1.0783 | 10.72% | 0.085 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 67% above SITM's recorded price of $139.23 (12 analysts)
- **[medium] `options_skew_extreme`:** SITM 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** SITM price down 4.5% with lower than average volume (971.59K vs 1.80M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
