---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.51
quant_composite_score: 22.74
market_cap: 1585369264.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 44.63
s5_dtc: 7.1
s5_pc_vol: 0.904
s5_em_5d_pct: 9.97
s5_div: 0.648
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: fbc1da7ee4e45c8ee6bfc17d642f0467fcb25fef803ca97e24b67fc32c5ff633
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.51 / 22.74 |
| Market Cap | $1.59B (Sweet Spot $2B-$80B: No) |
| Price | 79.67 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.264 / 0.784 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8665 / 0.7806 / 1.110 |
| Primary 0.45d Spread / OI / DTE | 17.39% / 41 / 51 |
| 25d Skew Norm / 5d Delta | 0.0494 / -0.0091 |
| 25d Call Wing (Spread / OI) | 21.54% / 107.0 |
| 25d Put Wing (Spread / OI) | 19.78% / 34.0 |
| Risk Note |  | convexity_gate: OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (2.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 44.63% | 7.1 | 0.9045 | 9.97% | 0.6477 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $152.74 was 95% above LEU's recorded price of $78.14 (21 analysts)
- **[medium] `sentiment_price_divergence`:** LEU sentiment reads bullish (0.75) while the share price fell 0.9% on Dec 28
- **[medium] `sentiment_price_divergence`:** LEU sentiment reads bullish (0.67) while the share price fell 0.9% on Dec 28
<!-- STAGE5_END -->
