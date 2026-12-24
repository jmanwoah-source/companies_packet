---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -66.28
quant_composite_score: 16.86
market_cap: 3263391294.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.8
s5_sv_pct: 43.36
s5_dtc: 2.6
s5_pc_vol: 0.778
s5_em_5d_pct: 8.32
s5_div: 0.454
s5_wc_mat: 0.721
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: c7abab8855e058615735c3950ac79c1b1b1bc101ce9810e379ff72c1841e293d
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.28 / 16.86 |
| Market Cap | $3.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 61.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.298 / 0.977 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5830 / 0.6644 / 0.877 |
| Primary 0.45d Spread / OI / DTE | 21.62% / 6 / 57 |
| 25d Skew Norm / 5d Delta | 0.0331 / -0.1535 |
| 25d Call Wing (Spread / OI) | 53.85% / 17.0 |
| 25d Put Wing (Spread / OI) | 41.67% / 10.0 |
| Risk Note |  | convexity_gate: spread 21.6%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.8 | 43.36% | 2.6 | 0.7778 | 8.32% | 0.4537 | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 28% above KLIC's recorded price of $57.12 (3 analysts)
- **[medium] `price_sentiment_divergence`:** KLIC price down 7.2% with significantly lower volume (0 vs 613.12K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (0.33) while the share price fell 1.8% on Dec 21

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
