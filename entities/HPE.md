---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 49.85
quant_composite_score: 74.93
market_cap: 63472185600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.5
s5_sv_pct: 29.06
s5_dtc: 2.14
s5_pc_vol: 0.377
s5_em_5d_pct: 8.32
s5_div: 0.133
s5_wc_mat: 0.401
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e989d796e17124dd83d0c09664b03869e06be0c1bc0bdbef8de350b598db531a
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.85 / 74.93 |
| Market Cap | $63.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 48.32 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.744 / 0.278 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5341 / 1.1449 / 0.467 |
| Primary 0.45d Spread / OI / DTE | 26.55% / 8 / 42 |
| 25d Skew Norm / 5d Delta | 0.1073 / N/A |
| 25d Call Wing (Spread / OI) | 13.68% / 9.0 |
| 25d Put Wing (Spread / OI) | 42.04% / 4.0 |
| Risk Note |  | convexity_gate: spread 26.5%; OI 8 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.28%), QTUM (1.39%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.5 | 29.06% | 2.14 | 0.3773 | 8.32% | 0.1333 | 0.401 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.39 was 36% above HPE's recorded price of $47.15 (21 analysts)
- **[medium] `price_sentiment_divergence`:** HPE price up 6.3% with significantly lower volume (0 vs 19.23M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** HPE price up 4.0% with significantly lower volume (0 vs 19.36M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-14, mat=0.401)
- [MODIFIED] •System security risks, data protection incidents, cyberattacks, systems integration issues, or other events could disrupt our internal operations or IT services provided to customers, and any such di
- [MODIFIED] •Any failure by us to identify, manage, and complete acquisitions and subsequent integrations, divestitures, and other significant transactions successfully could harm our financial results, business,
<!-- STAGE5_END -->
