---
ticker: ACLS
name: "Axcelis Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -50.81
quant_composite_score: 24.6
market_cap: 2972247288.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 46.11
s5_dtc: 4.51
s5_pc_vol: 0.127
s5_em_5d_pct: 7.56
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b1ddc72010a26c5343cda2a9491338f9b8e0f3b62cc456183135c88e1f0d573a
---

# Axcelis Technologies, Inc. (ACLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.81 / 24.60 |
| Market Cap | $2.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 96.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.358 / 0.834 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5876 / 0.7195 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 38.81% / 6 / 57 |
| 25d Skew Norm / 5d Delta | 0.0858 / 0.0762 |
| 25d Call Wing (Spread / OI) | 68.75% / 4.0 |
| 25d Put Wing (Spread / OI) | 55.42% / 1.0 |
| Risk Note |  | convexity_gate: spread 38.8%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AEHR]], [[AMAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.11% | 4.51 | 0.127 | 7.56% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $128.33 was 33% above ACLS's recorded price of $96.24 (3 analysts)
- **[medium] `short_interest_spike`:** Short interest in ACLS rose 32% to 1.76M shares (5.8% of float, ~5.1 days to cover)
- **[medium] `price_sentiment_divergence`:** ACLS price down 2.6% with significantly lower volume (68.19K vs 308.81K average, 0.2x), weak move that may not be sustainable
<!-- STAGE5_END -->
