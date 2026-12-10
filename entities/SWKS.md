---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -52.25
quant_composite_score: 23.88
market_cap: 19185273908.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 74.05
s5_dtc: 6.15
s5_pc_vol: 1.696
s5_em_5d_pct: 7.56
s5_div: 0.213
s5_wc_mat: 0.714
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 2720c6ed414926036a1d6c5b3fa9378933bf91c566fef1829e0923989e6da5e1
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.25 / 23.88 |
| Market Cap | $19.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.283 / 0.775 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5968 / 0.6876 / 0.868 |
| Primary 0.45d Spread / OI / DTE | 44.16% / 1524 / 36 |
| 25d Skew Norm / 5d Delta | 0.0819 / N/A |
| 25d Call Wing (Spread / OI) | 24.66% / 2129.0 |
| 25d Put Wing (Spread / OI) | 96.30% / 318.0 |
| Risk Note |  | convexity_gate: spread 44.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 74.05% | 6.15 | 1.6964 | 7.56% | 0.213 | 0.714 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SWKS surged to 461% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bearish (-0.50) while the share price rose 3.0% on Dec 8
- **[medium] `price_sentiment_divergence`:** SWKS price up 3.0% with lower than average volume (2.90M vs 3.94M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
