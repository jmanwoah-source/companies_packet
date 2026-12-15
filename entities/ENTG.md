---
ticker: ENTG
name: "Entegris, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.34
quant_composite_score: 22.83
market_cap: 21604392000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.57
s5_sv_pct: 54.34
s5_dtc: 2.32
s5_pc_vol: 0.52
s5_em_5d_pct: 10.65
s5_div: 0.097
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: a76d2633b2568c961c3606d785cd1dfd589adce3410befe13b29fa5d0400a528
---

# Entegris, Inc. (ENTG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.34 / 22.83 |
| Market Cap | $21.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.288 / 0.806 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7946 / 1.0904 / 0.729 |
| Primary 0.45d Spread / OI / DTE | 23.30% / 151 / 31 |
| 25d Skew Norm / 5d Delta | 0.0906 / 0.0015 |
| 25d Call Wing (Spread / OI) | 35.62% / 660.0 |
| 25d Put Wing (Spread / OI) | 51.33% / 552.0 |
| Risk Note |  | convexity_gate: spread 23.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MKSI]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.57 | 54.34% | 2.32 | 0.5196 | 10.65% | 0.0971 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MKSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $183.00 was 37% above ENTG's recorded price of $132.69 (15 analysts)
- **[medium] `price_sentiment_divergence`:** ENTG price down 6.2% with significantly lower volume (0 vs 3.13M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ENTG price down 8.7% with lower than average volume (2.74M vs 3.50M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
