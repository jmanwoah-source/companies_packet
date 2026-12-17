---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 41.74
quant_composite_score: 70.87
market_cap: 52017837863.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.86
s5_sv_pct: 54.45
s5_dtc: 1.4
s5_pc_vol: 0.822
s5_em_5d_pct: 12.16
s5_div: 0.092
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 6f41ae406a59be24219bf7806776dccbf4108492c193e9f2f803e56196092bce
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.74 / 70.87 |
| Market Cap | $52.02B (Sweet Spot $2B-$80B: Yes) |
| Price | 175.94 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.677 / 0.299 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7668 / 1.3913 / 0.551 |
| Primary 0.45d Spread / OI / DTE | 12.44% / 82 / 43 |
| 25d Skew Norm / 5d Delta | 0.0999 / 0.0050 |
| 25d Call Wing (Spread / OI) | 18.18% / 11.0 |
| 25d Put Wing (Spread / OI) | 16.67% / 31.0 |
| Risk Note |  | convexity_gate: OI 82 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.86 | 54.45% | 1.4 | 0.8217 | 12.16% | 0.0919 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $278.73 was 45% above BE's recorded price of $192.02 (26 analysts)
- **[medium] `price_sentiment_divergence`:** BE price up 7.8% with significantly lower volume (0 vs 15.21M average, 0.0x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** BE shows unusual volume drop: 6.79M vs 15.64M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
