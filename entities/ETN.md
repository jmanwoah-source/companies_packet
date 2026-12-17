---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -79.18
quant_composite_score: 10.41
market_cap: 124463745000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -34.86
s5_sv_pct: 28.18
s5_dtc: 2.67
s5_pc_vol: 3.864
s5_em_5d_pct: 6.26
s5_div: 0.065
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 15eab5bfbbb7790738e1bb8280bd3872a4934d59a7908bd63a168dbf807938a7
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.18 / 10.41 |
| Market Cap | $124.46B (Sweet Spot $2B-$80B: No) |
| Price | 320.37 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.183 / 1.098 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4259 / 0.5864 / 0.726 |
| Primary 0.45d Spread / OI / DTE | 16.15% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1296 / 0.0461 |
| 25d Call Wing (Spread / OI) | 33.60% / 2.0 |
| 25d Put Wing (Spread / OI) | 19.78% / 2.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -34.86 | 28.18% | 2.67 | 3.8643 | 6.26% | 0.0648 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[EMR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $444.77 was 41% above ETN's recorded price of $315.24 (26 analysts)
- **[medium] `sentisense_score_3std_deviation`:** ETN SentiSense Score is significantly above, 3.0 standard deviations above baseline (current: 47.08, baseline: 7.98)
- **[medium] `price_sentiment_divergence`:** ETN price up 2.9% with significantly lower volume (0 vs 2.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
