---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -9.83
quant_composite_score: 45.09
market_cap: 3558682595.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.29
s5_sv_pct: 70.2
s5_dtc: 4.43
s5_pc_vol: 18.25
s5_em_5d_pct: 9.55
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ddbbd68fd69f70af30db005faf4ce98a033c1810c0c94b9d3b329c4dfb08a995
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.83 / 45.09 |
| Market Cap | $3.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.462 / 0.546 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5837 / 1.0239 / 0.570 |
| Primary 0.45d Spread / OI / DTE | 37.21% / 10 / 29 |
| 25d Skew Norm / 5d Delta | 0.1670 / 0.0046 |
| 25d Call Wing (Spread / OI) | 133.33% / 25.0 |
| 25d Put Wing (Spread / OI) | 141.67% / 801.0 |
| Risk Note |  | convexity_gate: spread 37.2%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.29 | 70.2% | 4.43 | 18.25 | 9.55% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 43% above DIOD's recorded price of $80.36 (6 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on DIOD surged to 28% of volume, well above its 20-day avg of 19%
- **[medium] `options_pc_ratio_extreme`:** DIOD put/call volume ratio reached the 99th percentile of its 1-year range (18.25): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
