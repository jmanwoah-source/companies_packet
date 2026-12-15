---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -0.78
quant_composite_score: 49.61
market_cap: 3967600000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 46.98
s5_dtc: 2.21
s5_pc_vol: 104.138
s5_em_5d_pct: 14.16
s5_div: -0.337
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c22176bc7e36049df205eb232491af60e79719b2aadabda0133df94c18d21934
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -0.78 / 49.61 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.502 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9865 / 1.3474 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 7.23% / 159 / 31 |
| 25d Skew Norm / 5d Delta | 0.0649 / -0.0487 |
| 25d Call Wing (Spread / OI) | 44.07% / 814.0 |
| 25d Put Wing (Spread / OI) | 39.13% / 128.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 46.98% | 2.21 | 104.1383 | 14.16% | -0.3371 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 113% above MXL's recorded price of $42.60 (11 analysts)
- **[medium] `sentiment_price_divergence`:** MXL sentiment reads bullish (0.50) while the share price fell 2.3% on Dec 14
- **[high] `options_pc_ratio_extreme`:** MXL put/call volume ratio reached the 100th percentile of its 1-year range (104.14): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
