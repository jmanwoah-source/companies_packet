---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -69.24
quant_composite_score: 15.38
market_cap: 130279590000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.69
s5_sv_pct: 45.86
s5_dtc: 2.67
s5_pc_vol: 0.669
s5_em_5d_pct: 5.91
s5_div: 0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9de13b0060b8436985a8a1fc7a0e5760b97ec764745255b6d9d4f9a67219a329
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.24 / 15.38 |
| Market Cap | $130.28B (Sweet Spot $2B-$80B: No) |
| Price | 335.34 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.257 / 0.981 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4125 / 0.6126 / 0.673 |
| Primary 0.45d Spread / OI / DTE | 10.83% / 13 / 60 |
| 25d Skew Norm / 5d Delta | 0.1185 / -0.0866 |
| 25d Call Wing (Spread / OI) | 13.66% / 3.0 |
| 25d Put Wing (Spread / OI) | 15.03% / 44.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.69 | 45.86% | 2.67 | 0.6688 | 5.91% | 0.0032 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $441.04 was 32% above ETN's recorded price of $331.68 (26 analysts)
- **[medium] `price_sentiment_divergence`:** ETN price up 5.2% with significantly lower volume (0 vs 2.79M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentisense_score_3std_deviation`:** ETN SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 49.93, baseline: 7.92)
<!-- STAGE5_END -->
