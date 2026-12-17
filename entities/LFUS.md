---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -9.86
quant_composite_score: 45.07
market_cap: 9359411505.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 46.4
s5_dtc: 5.77
s5_pc_vol: 0.167
s5_em_5d_pct: 6.32
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 69a7a45b354337a683d15c88277b1ccce755ea5f7dfbfbe92979d7488911db30
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.86 / 45.07 |
| Market Cap | $9.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 368.43 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.522 / 0.607 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4220 / 0.6396 / 0.660 |
| Primary 0.45d Spread / OI / DTE | 18.30% / 2 / 29 |
| 25d Skew Norm / 5d Delta | 0.1697 / 0.0843 |
| 25d Call Wing (Spread / OI) | 42.02% / 5.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 3.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.4% | 5.77 | 0.1667 | 6.32% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.00 was 26% above LFUS's recorded price of $376.45 (6 analysts)
- **[medium] `price_sentiment_divergence`:** LFUS price up 4.6% with significantly lower volume (0 vs 177.70K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** LFUS sentiment reads bullish (0.50) while the share price fell 0.6% on Dec 15
<!-- STAGE5_END -->
