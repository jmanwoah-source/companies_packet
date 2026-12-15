---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -18.11
quant_composite_score: 40.94
market_cap: 83362095000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.42
s5_sv_pct: 54.5
s5_dtc: 3.43
s5_pc_vol: 1.098
s5_em_5d_pct: 6.74
s5_div: -0.199
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 488722ec3aa410aefed0643335d1fdff1c63cd0d095fc8fd239c15b0cb0528b3
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.11 / 40.94 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 435.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.481 / 0.636 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4798 / 0.6610 / 0.726 |
| Primary 0.45d Spread / OI / DTE | 17.85% / 153 / 31 |
| 25d Skew Norm / 5d Delta | 0.0825 / -0.0113 |
| 25d Call Wing (Spread / OI) | 39.49% / 737.0 |
| 25d Put Wing (Spread / OI) | 56.46% / 362.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (2.66%), QTUM (1.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.42 | 54.5% | 3.43 | 1.0976 | 6.74% | -0.1993 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $595.07 was 31% above SNPS's recorded price of $453.55 (25 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNPS surged to 23% of volume, well above its 20-day avg of 14%
- **[medium] `options_skew_extreme`:** SNPS 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
