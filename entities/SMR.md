---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 37.3
quant_composite_score: 68.65
market_cap: 1061513459.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.13
s5_sv_pct: 39.49
s5_dtc: 2.88
s5_pc_vol: 0.247
s5_em_5d_pct: 14.09
s5_div: -0.169
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: babf36cb7f202697a0969b56dab3d8dbc04f65b7e40e995301d0fe0659eaea67
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 37.30 / 68.65 |
| Market Cap | $1.06B (Sweet Spot $2B-$80B: No) |
| Price | 3.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.843 / 0.510 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0191 / 1.1839 / 0.861 |
| Primary 0.45d Spread / OI / DTE | 45.33% / 0 / 49 |
| 25d Skew Norm / 5d Delta | -0.3433 / -0.3462 |
| 25d Call Wing (Spread / OI) | 137.78% / 0.0 |
| 25d Put Wing (Spread / OI) | 80.85% / 0.0 |
| Risk Note |  | convexity_gate: spread 45.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.13 | 39.49% | 2.88 | 0.247 | 14.09% | -0.1689 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.09 was 107% above SMR's $3.91 price on Dec 4 (16 analysts)
- **[medium] `options_oi_wall_concentration`:** SMR has a large put open-interest wall at the $2.50 strike for 2026-12-11: 22,409 contracts, 18% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** SMR sentiment reads bearish (-0.22) while the share price rose 7.1% on Nov 27
<!-- STAGE5_END -->
