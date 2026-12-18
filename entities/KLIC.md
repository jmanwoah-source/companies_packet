---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.28
quant_composite_score: 11.36
market_cap: 3059792906.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.85
s5_sv_pct: 47.15
s5_dtc: 2.6
s5_pc_vol: 0.34
s5_em_5d_pct: 8.11
s5_div: 0.243
s5_wc_mat: 0.721
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: d82e6426b11840cdbfb2c926316890e392a9703808b66bc61acf88ad0fc6b41b
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.28 / 11.36 |
| Market Cap | $3.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 57.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.180 / 1.053 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4897 / 0.9363 / 0.523 |
| Primary 0.45d Spread / OI / DTE | 55.42% / 37 / 28 |
| 25d Skew Norm / 5d Delta | 0.1866 / N/A |
| 25d Call Wing (Spread / OI) | 180.95% / 113.0 |
| 25d Put Wing (Spread / OI) | 179.31% / 19.0 |
| Risk Note |  | convexity_gate: spread 55.4%; OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.85 | 47.15% | 2.6 | 0.34 | 8.11% | 0.2432 | 0.721 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** KLIC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** KLIC price up 5.0% with significantly lower volume (0 vs 547.72K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** KLIC put/call volume ratio reached the 97th percentile of its 1-year range (4.27): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
