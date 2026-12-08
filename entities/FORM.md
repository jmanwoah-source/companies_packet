---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.85
quant_composite_score: 69.92
market_cap: 6258919473.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 36.26
s5_dtc: 1.82
s5_pc_vol: 1.359
s5_em_5d_pct: 11.89
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 791a60abd766a90b1bc84aeddd12bdb73f3c132419c09324ebefc10c8f45f64a
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.85 / 69.92 |
| Market Cap | $6.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 79.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.600 / 0.241 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8413 / 1.0444 / 0.806 |
| Primary 0.45d Spread / OI / DTE | 33.09% / 214 / 38 |
| 25d Skew Norm / 5d Delta | 0.0668 / -0.0625 |
| 25d Call Wing (Spread / OI) | 66.67% / 39.0 |
| 25d Put Wing (Spread / OI) | 42.42% / 369.0 |
| Risk Note |  | convexity_gate: spread 33.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 36.26% | 1.82 | 1.3586 | 11.89% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $137.70 was 80% above FORM's recorded price of $76.47 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FORM surged to 186% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** FORM price down 4.2% with lower than average volume (842.93K vs 1.32M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
