---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -48.36
quant_composite_score: 25.82
market_cap: 2972536455.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.25
s5_sv_pct: 41.41
s5_dtc: 4.63
s5_pc_vol: 0.719
s5_em_5d_pct: 7.84
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: cd93057a78d09cb91708575eb5054aae5111f9e2d174c19a468b235fe02ba649
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.36 / 25.82 |
| Market Cap | $2.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.319 / 0.768 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6151 / 0.6569 / 0.936 |
| Primary 0.45d Spread / OI / DTE | 70.59% / 11 / 52 |
| 25d Skew Norm / 5d Delta | 0.0094 / -0.0237 |
| 25d Call Wing (Spread / OI) | 110.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 93.07% / 10.0 |
| Risk Note |  | convexity_gate: spread 70.6%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.25 | 41.41% | 4.63 | 0.7188 | 7.84% | None | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 29% above KLIC's recorded price of $56.79 (3 analysts)
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bearish (-1.00) while the share price rose 1.0% on Dec 28
- **[high] `volume_drop_anomaly`:** KLIC shows unusual volume drop: 145.48K vs 572.81K average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
