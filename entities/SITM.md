---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -81.14
quant_composite_score: 9.43
market_cap: 12818277807.0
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
s5_sv_pct: 64.17
s5_dtc: 2.85
s5_pc_vol: 0.822
s5_em_5d_pct: 12.23
s5_div: 0.597
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ec404661f5eadfc1c6562a7e7d9810d42921e378b692483c19a46d37582b74fe
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.14 / 9.43 |
| Market Cap | $12.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 424.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.146 / 1.108 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0745 / 4.0826 / 0.263 |
| Primary 0.45d Spread / OI / DTE | 76.34% / 78 / 36 |
| 25d Skew Norm / 5d Delta | -0.0074 / N/A |
| 25d Call Wing (Spread / OI) | 131.31% / 12.0 |
| 25d Put Wing (Spread / OI) | 78.99% / 27.0 |
| Risk Note |  | convexity_gate: spread 76.3%; OI 78 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 64.17% | 2.85 | 0.8221 | 12.23% | 0.597 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 64% above SITM's recorded price of $141.69 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SITM surged to 234% of volume, well above its 20-day avg of 24%
- **[medium] `sentiment_price_divergence`:** SITM sentiment reads bullish (0.50) while the share price fell 1.0% on Dec 9
<!-- STAGE5_END -->
