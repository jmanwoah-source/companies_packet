---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 44.19
quant_composite_score: 72.09
market_cap: 2895030320.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 47.55
s5_sv_pct: 38.83
s5_dtc: 3.59
s5_pc_vol: 0.866
s5_em_5d_pct: 9.69
s5_div: 0.189
s5_wc_mat: 0.097
s5_updated: "2026-12-09"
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
wiki_state_hash: c325fd94b08caf948d9e0dcb6010409d25d9061067550c11a07ef046c457a2f6
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.19 / 72.09 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.88 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.695 / 0.291 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6920 / 0.6767 / 1.023 |
| Primary 0.45d Spread / OI / DTE | 13.10% / 1004 / 37 |
| 25d Skew Norm / 5d Delta | 0.0358 / -0.2695 |
| 25d Call Wing (Spread / OI) | 23.42% / 2806.0 |
| 25d Put Wing (Spread / OI) | 69.03% / 1492.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 47.55 | 38.83% | 3.59 | 0.8661 | 9.69% | 0.1894 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 85% above ENPH's recorded price of $20.70 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ENPH surged to 96% of volume, well above its 20-day avg of 15%
- **[medium] `price_sentiment_divergence`:** ENPH price down 2.0% with lower than average volume (3.40M vs 4.92M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
