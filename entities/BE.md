---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 65.41
quant_composite_score: 82.7
market_cap: 63716973046.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.52
s5_sv_pct: 52.4
s5_dtc: 1.08
s5_pc_vol: 0.737
s5_em_5d_pct: 12.51
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9779fb89256f3cde90c6fae8f87abb997f46466245a2e3e103fa5fb96a0353be
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 65.41 / 82.70 |
| Market Cap | $63.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 215.51 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.006 / 0.341 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9076 / 1.4805 / 0.613 |
| Primary 0.45d Spread / OI / DTE | 12.62% / 25 / 46 |
| 25d Skew Norm / 5d Delta | 0.0843 / 0.0947 |
| 25d Call Wing (Spread / OI) | 35.44% / 1.0 |
| 25d Put Wing (Spread / OI) | 20.63% / 2.0 |
| Risk Note |  | convexity_gate: OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.52 | 52.4% | 1.08 | 0.7372 | 12.51% | -0.0028 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FCEL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** BE sentiment reads bullish (0.26) while the share price fell 9.0% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $278.73 was 29% above BE's recorded price of $215.51 (26 analysts)
- **[high] `mentions_3std_deviation`:** BE Mentions is significantly above, 8.6 standard deviations above baseline (current: 175.00, baseline: 27.69)
<!-- STAGE5_END -->
