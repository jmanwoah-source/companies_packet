---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.29
quant_composite_score: 44.36
market_cap: 4222400000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 42.22
s5_dtc: 2.21
s5_pc_vol: 0.201
s5_em_5d_pct: 14.16
s5_div: -0.017
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 26ec54d1e9257f16b3a10a58095dd45d63643b11ecd7184aab8f63a998e34e7b
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.29 / 44.36 |
| Market Cap | $4.22B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.413 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0445 / 1.4073 / 0.742 |
| Primary 0.45d Spread / OI / DTE | 33.77% / 5 / 36 |
| 25d Skew Norm / 5d Delta | 0.1136 / N/A |
| 25d Call Wing (Spread / OI) | 46.67% / 784.0 |
| 25d Put Wing (Spread / OI) | 13.79% / 127.0 |
| Risk Note |  | convexity_gate: spread 33.8%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 42.22% | 2.21 | 0.2013 | 14.16% | -0.0171 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 102% above MXL's recorded price of $44.90 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 69% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** MXL sentiment reads bullish (0.50) while the share price fell 1.5% on Dec 9
<!-- STAGE5_END -->
