---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -75.12
quant_composite_score: 12.44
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
s5_d30: -10.44
s5_sv_pct: 43.82
s5_dtc: 2.6
s5_pc_vol: 12.067
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6d0cfb3c9b95879e06794b7327badeee29bbdbce1910c642dd434ec4a077dda6
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.12 / 12.44 |
| Market Cap | $3.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.190 / 1.019 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7259 / 0.8730 / 0.832 |
| Primary 0.45d Spread / OI / DTE | 85.27% / 20 / 36 |
| 25d Skew Norm / 5d Delta | -0.0886 / N/A |
| 25d Call Wing (Spread / OI) | 150.77% / 23.0 |
| 25d Put Wing (Spread / OI) | 152.00% / 20.0 |
| Risk Note |  | convexity_gate: spread 85.3%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 43.82% | 2.6 | 12.0667 | 9.01% | None | 0.721 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KLIC surged to 154% of volume, well above its 20-day avg of 14%
- **[medium] `options_pc_ratio_extreme`:** KLIC put/call volume ratio reached the 98th percentile of its 1-year range (12.07): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** KLIC sentiment reads bullish (1.00) while the share price fell 1.6% on Dec 8

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
