---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 52.94
quant_composite_score: 76.47
market_cap: 63716973046.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.3
s5_sv_pct: 56.49
s5_dtc: 1.08
s5_pc_vol: 0.756
s5_em_5d_pct: 12.85
s5_div: 0.182
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: abf49479c866b09134efd6c6f288d32a2ec08883066c54ffe0311d9faf102da8
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.94 / 76.47 |
| Market Cap | $63.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 215.51 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.784 / 0.284 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8872 / 1.4660 / 0.605 |
| Primary 0.45d Spread / OI / DTE | 8.33% / 2420 / 37 |
| 25d Skew Norm / 5d Delta | 0.0840 / 0.0080 |
| 25d Call Wing (Spread / OI) | 9.15% / 2942.0 |
| 25d Put Wing (Spread / OI) | 7.11% / 2080.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.3 | 56.49% | 1.08 | 0.7559 | 12.85% | 0.1825 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $278.73 was 47% above BE's recorded price of $188.74 (26 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BE surged to 103% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** BE price down 3.3% with lower than average volume (12.19M vs 18.75M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
