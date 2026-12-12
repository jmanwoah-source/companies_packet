---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -70.89
quant_composite_score: 14.55
market_cap: 36425444590.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 56.85
s5_dtc: 2.86
s5_pc_vol: 1.149
s5_em_5d_pct: 4.26
s5_div: 0.402
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: fc9707e0fcf703d087c5165fd1e481f2924bf52cea8bcd3e16f302f713f87cef
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.89 / 14.55 |
| Market Cap | $36.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 0.977 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2741 / 0.3236 / 0.847 |
| Primary 0.45d Spread / OI / DTE | 102.44% / 340 / 35 |
| 25d Skew Norm / 5d Delta | 0.1514 / N/A |
| 25d Call Wing (Spread / OI) | 77.42% / 3277.0 |
| 25d Put Wing (Spread / OI) | 94.74% / 396.0 |
| Risk Note |  | convexity_gate: spread 102.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 56.85% | 2.86 | 1.1495 | 4.26% | 0.4019 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,533 contracts, 32% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** CCI sentiment reads bullish (0.50) while the share price fell 1.2% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 317% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
