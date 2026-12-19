---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 60.28
quant_composite_score: 80.14
market_cap: 2526984040.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 59.46
s5_dtc: 6.98
s5_pc_vol: 0.024
s5_em_5d_pct: 7.84
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d0aaa006fd7ef793bd95438590bfcc8a34baefaa4e14f0bbf32287c2e25261fb
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.28 / 80.14 |
| Market Cap | $2.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.740 / 0.147 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6032 / 0.8893 / 0.678 |
| Primary 0.45d Spread / OI / DTE | 123.81% / 40 / 28 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 55.32% / 124.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 123.8%; OI 40 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 59.46% | 6.98 | 0.0238 | 7.84% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 27% above POWI's recorded price of $45.99 (4 analysts)
- **[medium] `price_sentiment_divergence`:** POWI price up 6.5% with significantly lower volume (0 vs 647.97K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** POWI put/call volume ratio reached the 98th percentile of its 1-year range (14.00): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
