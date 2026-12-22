---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -64.76
quant_composite_score: 17.62
market_cap: 3263391294.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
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
wiki_state_hash: 83820573c6d2b315e89512117021b51eee6528759669b1f41d1097832da2c6cc
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.76 / 17.62 |
| Market Cap | $3.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 61.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.310 / 0.965 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6141 / 0.7740 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 102.44% / 0 / 59 |
| 25d Skew Norm / 5d Delta | -0.0446 / -0.4764 |
| 25d Call Wing (Spread / OI) | 137.50% / 1.0 |
| 25d Put Wing (Spread / OI) | 42.55% / 8.0 |
| Risk Note |  | convexity_gate: spread 102.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 44, tag: CLEAN_WINDOW)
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
