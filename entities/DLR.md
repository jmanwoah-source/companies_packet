---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -56.25
quant_composite_score: 21.88
market_cap: 66074615641.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.97
s5_sv_pct: 60.69
s5_dtc: 3.44
s5_pc_vol: 0.994
s5_em_5d_pct: 3.78
s5_div: 0.306
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: fee2ac2ea473800585ee4f7c77c8fb02d7a8a51b6986a2fbdbd65b75391c368d
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.25 / 21.88 |
| Market Cap | $66.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 174.65 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.279 / 0.820 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3239 / 0.3205 / 1.010 |
| Primary 0.45d Spread / OI / DTE | 15.83% / 24 / 52 |
| 25d Skew Norm / 5d Delta | -0.0179 / -0.1403 |
| 25d Call Wing (Spread / OI) | 73.87% / 31.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 141.0 |
| Risk Note |  | convexity_gate: OI 24 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.97 | 60.69% | 3.44 | 0.9938 | 3.78% | 0.3063 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 26% above DLR's recorded price of $175.67 (33 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on DLR surged to 25% of volume, well above its 20-day avg of 14%
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bearish (-0.50) while the share price rose 0.6% on Dec 28
<!-- STAGE5_END -->
