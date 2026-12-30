---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.69
quant_composite_score: 22.66
market_cap: 2972536455.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 36.91
s5_dtc: 4.63
s5_pc_vol: 0.526
s5_em_5d_pct: 7.15
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: b5dffd9aa1e740b3d3c3e0cdd40a0fcc036e265831b064b80b74e5a1d93de1ae
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.69 / 22.66 |
| Market Cap | $2.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.282 / 0.804 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6623 / 0.6276 / 1.055 |
| Primary 0.45d Spread / OI / DTE | 82.35% / 11 / 51 |
| 25d Skew Norm / 5d Delta | -0.1883 / -0.2214 |
| 25d Call Wing (Spread / OI) | 118.18% / 1.0 |
| 25d Put Wing (Spread / OI) | 98.90% / 11.0 |
| Risk Note |  | convexity_gate: spread 82.4%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 36.91% | 4.63 | 0.5263 | 7.15% | None | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 32% above KLIC's recorded price of $55.47 (3 analysts)
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (0.67) while the share price fell 2.3% on Dec 29
- **[medium] `price_sentiment_divergence`:** KLIC price down 2.3% with significantly lower volume (0 vs 566.66K average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
