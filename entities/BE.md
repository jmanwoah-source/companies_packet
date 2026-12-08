---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 40.04
quant_composite_score: 70.02
market_cap: 63716973046.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -53.18
s5_sv_pct: 48.06
s5_dtc: 1.08
s5_pc_vol: 1.033
s5_em_5d_pct: 13.33
s5_div: 0.096
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6671a2570194a719a1689e99e27290a6f805b793520dacc9e9958d18d43bba2d
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.04 / 70.02 |
| Market Cap | $63.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 215.51 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.718 / 0.357 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8985 / 1.5116 / 0.594 |
| Primary 0.45d Spread / OI / DTE | 5.33% / 2406 / 38 |
| 25d Skew Norm / 5d Delta | 0.0733 / 0.0837 |
| 25d Call Wing (Spread / OI) | 6.64% / 2755.0 |
| 25d Put Wing (Spread / OI) | 3.16% / 5171.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -53.18 | 48.06% | 1.08 | 1.0332 | 13.33% | 0.0957 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FCEL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $278.73 was 42% above BE's recorded price of $195.27 (26 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BE surged to 84% of volume, well above its 20-day avg of 23%
- **[medium] `price_sentiment_divergence`:** BE price down 9.4% with lower than average volume (14.78M vs 18.95M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
