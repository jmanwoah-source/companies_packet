---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -39.37
quant_composite_score: 30.31
market_cap: 3193586132.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.4
s5_sv_pct: 30.28
s5_dtc: 2.86
s5_pc_vol: 0.542
s5_em_5d_pct: 9.83
s5_div: -0.108
s5_wc_mat: 0.721
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 2bb83e01703ce4ab26db024a259926f1383eabc170851027829278dc9b6cca22
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.37 / 30.31 |
| Market Cap | $3.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.431 / 0.785 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6763 / 0.9215 / 0.734 |
| Primary 0.45d Spread / OI / DTE | 59.57% / 20 / 39 |
| 25d Skew Norm / 5d Delta | 0.1245 / -0.0640 |
| 25d Call Wing (Spread / OI) | 177.78% / 87.0 |
| 25d Put Wing (Spread / OI) | 156.63% / 20.0 |
| Risk Note |  | convexity_gate: spread 59.6%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.4 | 30.28% | 2.86 | 0.5417 | 9.83% | -0.1077 | 0.721 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** KLIC 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (1.00) while the share price fell 6.8% on Dec 4
- **[medium] `analyst_target_divergence`:** Analyst mean target $77.00 was 27% above KLIC's recorded price of $60.39 (3 analysts)

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
