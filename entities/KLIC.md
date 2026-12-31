---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -47.19
quant_composite_score: 26.41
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
s5_d30: 5.53
s5_sv_pct: 25.59
s5_dtc: 4.63
s5_pc_vol: 0.833
s5_em_5d_pct: 8.11
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 1c78c8406c3ba078cc3933dd6bb721580300407459caff185461749ece678d3f
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.19 / 26.41 |
| Market Cap | $2.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.338 / 0.774 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6157 / 0.6181 / 0.996 |
| Primary 0.45d Spread / OI / DTE | 69.57% / 2 / 50 |
| 25d Skew Norm / 5d Delta | 0.0255 / N/A |
| 25d Call Wing (Spread / OI) | 129.03% / 1.0 |
| 25d Put Wing (Spread / OI) | 87.72% / 11.0 |
| Risk Note |  | convexity_gate: spread 69.6%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 25.59% | 4.63 | 0.8333 | 8.11% | None | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 34% above KLIC's recorded price of $54.60 (3 analysts)
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (0.67) while the share price fell 2.3% on Dec 29
- **[medium] `volume_drop_anomaly`:** KLIC shows unusual volume drop: 246.16K vs 551.55K average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
