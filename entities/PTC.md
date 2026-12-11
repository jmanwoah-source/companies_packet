---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -34.42
quant_composite_score: 32.79
market_cap: 21423547299.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 22.84
s5_sv_pct: 31.38
s5_dtc: 2.06
s5_pc_vol: 18.0
s5_em_5d_pct: 1.38
s5_div: -0.021
s5_wc_mat: 0.741
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7e87310e0d59dd4459a8d012637428d8a1de1c8bf284f8a5c93324ce1c574769
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.42 / 32.79 |
| Market Cap | $21.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.50 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.340 / 0.645 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 142.86% / 1947.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.96%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.84 | 31.38% | 2.06 | 18.0 | 1.38% | -0.0211 | 0.741 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** PTC 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** PTC put/call volume ratio reached the 96th percentile of its 1-year range (18.00): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PTC surged to 82% of volume, well above its 20-day avg of 11%

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
