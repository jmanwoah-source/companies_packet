---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -2.42
quant_composite_score: 48.79
market_cap: 1037659224.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.86
s5_sv_pct: 38.4
s5_dtc: 2.88
s5_pc_vol: 0.209
s5_em_5d_pct: 12.65
s5_div: 0.37
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: b282b92f246922b0d92c1b39325a1601529360431cc49b29396a579c952ee94e
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.42 / 48.79 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 3.48 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.583 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9390 / 1.1736 / 0.800 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 2277 / 45 |
| 25d Skew Norm / 5d Delta | 0.0465 / N/A |
| 25d Call Wing (Spread / OI) | 5.71% / 4023.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 2866.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.86 | 38.4% | 2.88 | 0.2087 | 12.65% | 0.3702 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.09 sits 117% above current price $3.72 for SMR (16 analysts)
- **[medium] `options_oi_wall_concentration`:** SMR has a large put open-interest wall at the $2.50 strike for 2026-12-11: 22,409 contracts, 18% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** SMR sentiment reads bearish (-0.22) while the share price rose 7.1% on Nov 27
<!-- STAGE5_END -->
