---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -34.5
quant_composite_score: 32.75
market_cap: 2029355467.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.09
s5_sv_pct: 41.51
s5_dtc: 7.51
s5_pc_vol: 0.086
s5_em_5d_pct: 10.52
s5_div: 0.287
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 2db043b743c0bb416cdc335c64eb3ce6e3db1138bc55ff7e5daa8bc2b585ba2b
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.50 / 32.75 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.229 / 0.535 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8410 / 0.6752 / 1.246 |
| Primary 0.45d Spread / OI / DTE | 108.20% / 13 / 57 |
| 25d Skew Norm / 5d Delta | 0.0050 / N/A |
| 25d Call Wing (Spread / OI) | 184.00% / 47.0 |
| 25d Put Wing (Spread / OI) | 86.18% / 23.0 |
| Risk Note |  | convexity_gate: spread 108.2%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.09 | 41.51% | 7.51 | 0.0857 | 10.52% | 0.2868 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AEHR]], [[FORM]], [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 69% above COHU's recorded price of $40.08 (8 analysts)
- **[medium] `volume_drop_anomaly`:** COHU shows unusual volume drop: 341.62K vs 692.71K average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** COHU price down 6.5% with lower than average volume (538.22K vs 735.75K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
