---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -29.71
quant_composite_score: 35.15
market_cap: 2029355467.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 56.15
s5_dtc: 7.51
s5_pc_vol: 0.522
s5_em_5d_pct: 11.48
s5_div: 0.344
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 5f5bd5de2b3c96806b389917c144fcc75eeb6af560caa4fa5aeaafec6ed523b8
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -29.71 / 35.15 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.483 / 0.743 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7992 / 0.9088 / 0.879 |
| Primary 0.45d Spread / OI / DTE | 77.09% / 13 / 60 |
| 25d Skew Norm / 5d Delta | 0.0079 / -0.2795 |
| 25d Call Wing (Spread / OI) | 136.36% / 56.0 |
| 25d Put Wing (Spread / OI) | 136.84% / 23.0 |
| Risk Note |  | convexity_gate: spread 77.1%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 56.15% | 7.51 | 0.5217 | 11.48% | 0.3437 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 55% above COHU's recorded price of $43.71 (8 analysts)
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bearish (-0.50) while the share price rose 6.0% on Dec 17
- **[medium] `price_sentiment_divergence`:** COHU price up 6.0% with significantly lower volume (0 vs 722.86K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
