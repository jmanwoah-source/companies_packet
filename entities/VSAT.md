---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -75.03
quant_composite_score: 12.48
market_cap: 8484996736.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.22
s5_sv_pct: 51.19
s5_dtc: 2.62
s5_pc_vol: 0.429
s5_em_5d_pct: 8.94
s5_div: 0.155
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 146f9c3492acd8057b7a13ee36e322f5670b94fba0910d2db06be6589b5e3954
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.03 / 12.48 |
| Market Cap | $8.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.96 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.154 / 0.982 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7347 / 0.6853 / 1.072 |
| Primary 0.45d Spread / OI / DTE | 14.29% / 151 / 57 |
| 25d Skew Norm / 5d Delta | -0.0357 / -0.0709 |
| 25d Call Wing (Spread / OI) | 13.79% / 503.0 |
| 25d Put Wing (Spread / OI) | 15.79% / 43.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 51.19% | 2.62 | 0.4291 | 8.94% | 0.1553 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** VSAT sentiment reads bullish (0.11) while the share price fell 4.6% on Dec 24
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 74% above VSAT's recorded price of $60.96 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,583 contracts, 53% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
