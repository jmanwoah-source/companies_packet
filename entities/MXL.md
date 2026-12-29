---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -6.96
quant_composite_score: 46.52
market_cap: 4299750000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.37
s5_sv_pct: 34.19
s5_dtc: 3.2
s5_pc_vol: 0.763
s5_em_5d_pct: 11.96
s5_div: 0.117
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 458420b48cb579d6225a1422076db874c1b52fc9d303d3d8d2f4a0888ad26745
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -6.96 / 46.52 |
| Market Cap | $4.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.472 / 0.531 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9742 / 1.0034 / 0.971 |
| Primary 0.45d Spread / OI / DTE | 26.80% / 47 / 52 |
| 25d Skew Norm / 5d Delta | 0.0860 / 0.0342 |
| 25d Call Wing (Spread / OI) | 39.08% / 188.0 |
| 25d Put Wing (Spread / OI) | 33.85% / 19.0 |
| Risk Note |  | convexity_gate: spread 26.8%; OI 47 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.37 | 34.19% | 3.2 | 0.763 | 11.96% | 0.1174 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.09 was 91% above MXL's recorded price of $46.41 (11 analysts)
- **[medium] `price_sentiment_divergence`:** MXL price down 4.4% with significantly lower volume (689.49K vs 1.54M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** MXL shows unusual volume drop: 689.49K vs 1.54M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
