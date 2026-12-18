---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 56.94
quant_composite_score: 78.47
market_cap: 4265245800.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.22
s5_sv_pct: 79.99
s5_dtc: 3.11
s5_pc_vol: 0.5
s5_em_5d_pct: 7.15
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ceb00b5f9e597841499555913a02fac23d6819f7e568bf26b24163661b1aad1d
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.94 / 78.47 |
| Market Cap | $4.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 273.94 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.785 / 0.236 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4788 / 0.7407 / 0.646 |
| Primary 0.45d Spread / OI / DTE | 56.12% / 15 / 28 |
| 25d Skew Norm / 5d Delta | 0.2508 / N/A |
| 25d Call Wing (Spread / OI) | 122.87% / 15.0 |
| 25d Put Wing (Spread / OI) | 162.46% / 5.0 |
| Risk Note |  | convexity_gate: spread 56.1%; OI 15 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.22 | 79.99% | 3.11 | 0.5 | 7.15% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in MYRG rose 20% to 792.11K shares (5.2% of float, ~3.1 days to cover)
- **[high] `mentions_3std_deviation`:** MYRG Mentions is significantly above, 4.7 standard deviations above baseline (current: 13.00, baseline: 3.23)
- **[medium] `mention_anomaly`:** MYRG experiencing significant mention volume spike: 13 mentions (3.3σ above its recent baseline)
<!-- STAGE5_END -->
