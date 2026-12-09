---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -39.89
quant_composite_score: 30.06
market_cap: 87085603920.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.07
s5_sv_pct: 54.31
s5_dtc: 2.49
s5_pc_vol: 1.272
s5_em_5d_pct: 3.71
s5_div: 0.098
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 298e9a0226f12b7bdc617fbd8dcf3e5a79f7faf1a6fa50932c05a9a244370bfa
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.89 / 30.06 |
| Market Cap | $87.09B (Sweet Spot $2B-$80B: No) |
| Price | 187.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.402 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2277 / 0.2625 / 0.867 |
| Primary 0.45d Spread / OI / DTE | 24.00% / 852 / 37 |
| 25d Skew Norm / 5d Delta | 0.2885 / N/A |
| 25d Call Wing (Spread / OI) | 34.04% / 1644.0 |
| 25d Put Wing (Spread / OI) | 64.35% / 242.0 |
| Risk Note |  | convexity_gate: spread 24.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.23%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.07 | 54.31% | 2.49 | 1.2721 | 3.71% | 0.0977 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 121% of volume, well above its 20-day avg of 15%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 253% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.33) while the share price fell 1.5% on Dec 7
<!-- STAGE5_END -->
