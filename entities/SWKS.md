---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -35.32
quant_composite_score: 32.34
market_cap: 18367979830.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 71.32
s5_dtc: 6.15
s5_pc_vol: 0.144
s5_em_5d_pct: 7.42
s5_div: 0.256
s5_wc_mat: 0.714
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 4e81961ba9186419093629919293ff5c81a23c6e2558c8190fb71b550f51d5bb
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.32 / 32.34 |
| Market Cap | $18.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.407 / 0.721 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5768 / 0.6666 / 0.865 |
| Primary 0.45d Spread / OI / DTE | 34.15% / 1525 / 32 |
| 25d Skew Norm / 5d Delta | -0.0463 / -0.1375 |
| 25d Call Wing (Spread / OI) | 77.78% / 1800.0 |
| 25d Put Wing (Spread / OI) | 32.43% / 2432.0 |
| Risk Note |  | convexity_gate: spread 34.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.15%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 71.32% | 6.15 | 0.144 | 7.42% | 0.2564 | 0.714 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** SWKS price down 3.7% with lower than average volume (2.24M vs 3.81M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SWKS surged to 461% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bearish (-0.50) while the share price rose 3.0% on Dec 8

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
