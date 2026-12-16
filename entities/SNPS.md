---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -15.82
quant_composite_score: 42.09
market_cap: 83362095000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.31
s5_sv_pct: 51.27
s5_dtc: 3.43
s5_pc_vol: 1.585
s5_em_5d_pct: 6.94
s5_div: -0.223
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 1b3257848415bf88d0cae0db7b97ec63e8a9b25d5880d2db623bd0b05729be79
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.82 / 42.09 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 435.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.565 / 0.701 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4773 / 0.6535 / 0.730 |
| Primary 0.45d Spread / OI / DTE | 29.93% / 200 / 30 |
| 25d Skew Norm / 5d Delta | 0.0624 / 0.0474 |
| 25d Call Wing (Spread / OI) | 68.46% / 745.0 |
| 25d Put Wing (Spread / OI) | 47.71% / 555.0 |
| Risk Note |  | convexity_gate: spread 29.9% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -8, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (2.66%), QTUM (1.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.31 | 51.27% | 3.43 | 1.5852 | 6.94% | -0.2225 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $595.07 was 33% above SNPS's recorded price of $447.22 (25 analysts)
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.77) while the share price fell 1.4% on Dec 15
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNPS surged to 23% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
