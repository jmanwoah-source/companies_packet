---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.76
quant_composite_score: 11.62
market_cap: 3193586132.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.27
s5_sv_pct: 33.91
s5_dtc: 2.6
s5_pc_vol: 1.932
s5_em_5d_pct: 8.94
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-11"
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
wiki_state_hash: 5767ac04ce229b78ac5fef628c032f6f26e9e5d4af01e364d67e3de278bad68a
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.76 / 11.62 |
| Market Cap | $3.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.165 / 1.027 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5180 / 0.8729 / 0.593 |
| Primary 0.45d Spread / OI / DTE | 101.75% / 20 / 35 |
| 25d Skew Norm / 5d Delta | 0.4566 / N/A |
| 25d Call Wing (Spread / OI) | 172.41% / 36.0 |
| 25d Put Wing (Spread / OI) | 141.46% / 20.0 |
| Risk Note |  | convexity_gate: spread 101.8%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.27 | 33.91% | 2.6 | 1.9322 | 8.94% | None | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 33% above KLIC's recorded price of $55.21 (3 analysts)
- **[medium] `price_sentiment_divergence`:** KLIC price down 6.9% with lower than average volume (427.48K vs 691.11K average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KLIC surged to 154% of volume, well above its 20-day avg of 14%

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
