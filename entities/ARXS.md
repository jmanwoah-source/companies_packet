---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -11.41
quant_composite_score: 44.3
market_cap: 23242441212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 39.24
s5_dtc: 8.8
s5_pc_vol: 0.933
s5_em_5d_pct: 7.84
s5_div: null
s5_wc_mat: 0.027
s5_updated: "2026-12-14"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: c6af7a319b712eb5c76805a1c5720d479804a63f07d76ba75e1e4fc617d79e95
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.41 / 44.30 |
| Market Cap | $23.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.561 / 0.658 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4864 / 0.5825 / 0.835 |
| Primary 0.45d Spread / OI / DTE | 82.76% / 21 / 32 |
| 25d Skew Norm / 5d Delta | -0.0524 / N/A |
| 25d Call Wing (Spread / OI) | 183.10% / 3.0 |
| 25d Put Wing (Spread / OI) | 83.08% / 27.0 |
| Risk Note |  | convexity_gate: spread 82.8%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 39.24% | 8.8 | 0.9333 | 7.84% | None | 0.027 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HWM]]

### PRO Anomalies
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $989.0M worth of shares across 8 trades in the past 30 days
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.44 was 27% above ARXS's recorded price of $52.20 (9 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ARXS surged to 99% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
