---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 13.13
quant_composite_score: 56.57
market_cap: 50304800000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.54
s5_sv_pct: 61.4
s5_dtc: 4.35
s5_pc_vol: 0.538
s5_em_5d_pct: 5.5
s5_div: -0.167
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a6206e5574199dbecea050d9e1159fee1c7aa716a376f88b1c07c679a992f96b
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 13.13 / 56.57 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 241.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.623 / 0.511 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4170 / 0.3919 / 1.064 |
| Primary 0.45d Spread / OI / DTE | 54.24% / 213 / 37 |
| 25d Skew Norm / 5d Delta | -0.0199 / 0.1945 |
| 25d Call Wing (Spread / OI) | 96.55% / 696.0 |
| 25d Put Wing (Spread / OI) | 104.07% / 581.0 |
| Risk Note |  | convexity_gate: spread 54.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -15, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.54 | 61.4% | 4.35 | 0.5379 | 5.5% | -0.1667 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 was 28% above ADSK's recorded price of $240.10 (34 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ADSK surged to 225% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ADSK surged to 202% of volume, well above its 20-day avg of 23%
<!-- STAGE5_END -->
