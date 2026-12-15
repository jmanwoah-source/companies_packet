---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -12.29
quant_composite_score: 43.85
market_cap: 23242441212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 34.56
s5_dtc: 8.8
s5_pc_vol: 2.067
s5_em_5d_pct: 7.36
s5_div: 0.542
s5_wc_mat: 0.027
s5_updated: "2026-12-15"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 07d5b2c3d5957bb14bb454b640510a4f193551c88a813f6e8bbb61e0b310fec1
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.29 / 43.85 |
| Market Cap | $23.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.468 / 0.573 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5892 / 0.5817 / 1.013 |
| Primary 0.45d Spread / OI / DTE | 103.23% / 21 / 31 |
| 25d Skew Norm / 5d Delta | -0.1943 / N/A |
| 25d Call Wing (Spread / OI) | 72.73% / 3.0 |
| 25d Put Wing (Spread / OI) | 33.33% / 27.0 |
| Risk Note |  | convexity_gate: spread 103.2%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 34.56% | 8.8 | 2.0667 | 7.36% | 0.5416 | 0.027 |

### PRO Anomalies
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $989.0M worth of shares across 8 trades in the past 30 days
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.44 was 27% above ARXS's recorded price of $52.20 (9 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ARXS surged to 99% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
