---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.59
quant_composite_score: 11.2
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
s5_d30: -31.37
s5_sv_pct: 47.46
s5_dtc: 2.6
s5_pc_vol: 4.273
s5_em_5d_pct: 7.77
s5_div: 0.107
s5_wc_mat: 0.721
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 4eab37404efb7e8c9784df84e82130320710d83330891cffa573c242236a2acc
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.59 / 11.20 |
| Market Cap | $3.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 57.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.202 / 1.081 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5158 / 0.9215 / 0.560 |
| Primary 0.45d Spread / OI / DTE | 141.75% / 37 / 29 |
| 25d Skew Norm / 5d Delta | 0.4318 / -0.0248 |
| 25d Call Wing (Spread / OI) | 180.95% / 88.0 |
| 25d Put Wing (Spread / OI) | 178.38% / 19.0 |
| Risk Note |  | convexity_gate: spread 141.7%; OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.37 | 47.46% | 2.6 | 4.2727 | 7.77% | 0.1072 | 0.721 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** KLIC put/call volume ratio reached the 97th percentile of its 1-year range (4.27): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** KLIC price up 6.9% with significantly lower volume (0 vs 534.43K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (1.00) while the share price fell 0.4% on Dec 15

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
