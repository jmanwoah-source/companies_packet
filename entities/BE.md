---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 61.57
quant_composite_score: 80.79
market_cap: 62803393877.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.21
s5_sv_pct: 56.49
s5_dtc: 1.6
s5_pc_vol: 0.47
s5_em_5d_pct: 9.76
s5_div: 0.373
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 75e869c3e640c3556dff9ea317e6420549be84110b0963a989ce6f6c95531b47
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 61.57 / 80.79 |
| Market Cap | $62.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 212.42 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.871 / 0.261 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8002 / 1.1102 / 0.721 |
| Primary 0.45d Spread / OI / DTE | 1.96% / 1638 / 57 |
| 25d Skew Norm / 5d Delta | 0.0277 / -0.0284 |
| 25d Call Wing (Spread / OI) | 7.67% / 3553.0 |
| 25d Put Wing (Spread / OI) | 7.13% / 2849.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.21 | 56.49% | 1.6 | 0.4701 | 9.76% | 0.3729 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $274.68 was 29% above BE's recorded price of $212.42 (25 analysts)
- **[medium] `sentiment_price_divergence`:** BE sentiment reads bullish (0.25) while the share price fell 2.3% on Dec 24
- **[medium] `options_pc_ratio_extreme`:** BE put/call volume ratio fell to the 4th percentile of its 1-year range (0.47): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
