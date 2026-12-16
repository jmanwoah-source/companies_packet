---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 9.61
quant_composite_score: 54.81
market_cap: 3967600000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 57.01
s5_dtc: 2.21
s5_pc_vol: 0.947
s5_em_5d_pct: 13.54
s5_div: -0.227
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c7dcd27ee58387e8fd31cbf235a196ab2b9bbda0a0e6aad143c804d2a3232b8c
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.61 / 54.81 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.591 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0190 / 1.3324 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 44.90% / 114 / 30 |
| 25d Skew Norm / 5d Delta | 0.1158 / -0.0919 |
| 25d Call Wing (Spread / OI) | 75.86% / 301.0 |
| 25d Put Wing (Spread / OI) | 61.39% / 148.0 |
| Risk Note |  | convexity_gate: spread 44.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 57.01% | 2.21 | 0.9473 | 13.54% | -0.2268 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 111% above MXL's recorded price of $43.07 (11 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 24% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** MXL sentiment reads bullish (0.50) while the share price fell 2.3% on Dec 14
<!-- STAGE5_END -->
