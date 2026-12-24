---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 28.0
quant_composite_score: 64.0
market_cap: 2904292300.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 31.12
s5_sv_pct: 28.57
s5_dtc: 4.58
s5_pc_vol: 0.631
s5_em_5d_pct: 9.07
s5_div: 0.12
s5_wc_mat: 0.097
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 228c8836ca1ebc13e8b721662c28101d40f57ae67d7cdf09ced05a002449734a
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.00 / 64.00 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.444 / 0.200 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7157 / 0.4482 / 1.597 |
| Primary 0.45d Spread / OI / DTE | 12.79% / 916 / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 24.32% / 741.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.12 | 28.57% | 4.58 | 0.6313 | 9.07% | 0.1203 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.06 was 77% above ENPH's recorded price of $21.46 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.8% with significantly lower volume (0 vs 3.98M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.5% with significantly lower volume (0 vs 3.91M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
