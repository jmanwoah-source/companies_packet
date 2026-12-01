---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -41.34
quant_composite_score: 29.33
market_cap: 22609730312.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.99
s5_sv_pct: 47.67
s5_dtc: 8.02
s5_pc_vol: 0.0
s5_em_5d_pct: 7.97
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 582dd85e9a618d2c6cb36728271531a86e15a86ecf721d767ae1424119b15b48
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -41.34 / 29.33 |
| Market Cap | $22.61B (Sweet Spot $2B-$80B: Yes) |
| Price | 52.53 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.214 / 0.588 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6089 / 0.5142 / 1.184 |
| Primary 0.45d Spread / OI / DTE | 122.69% / 1 / 45 |
| 25d Skew Norm / 5d Delta | -0.0103 / N/A |
| 25d Call Wing (Spread / OI) | 193.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 170.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 122.7%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.99 | 47.67% | 8.02 | 0.0 | 7.97% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.50 sits 25% above current price $52.80 for ARXS (10 analysts)
- **[medium] `price_sentiment_divergence`:** ARXS price up 3.6% with significantly lower volume (282.68K vs 662.75K average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 282.68K vs 662.75K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
