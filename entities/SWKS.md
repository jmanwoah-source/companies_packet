---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.94
quant_composite_score: 25.03
market_cap: 18367979830.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 73.84
s5_dtc: 6.15
s5_pc_vol: 2.528
s5_em_5d_pct: 8.11
s5_div: 0.12
s5_wc_mat: 0.714
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 664ec9a8f7ce852fd524d945cde59e33dd5569522b1918f8974efdc6fea839a3
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.94 / 25.03 |
| Market Cap | $18.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.371 / 0.838 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5429 / 0.6562 / 0.827 |
| Primary 0.45d Spread / OI / DTE | 110.79% / 171 / 30 |
| 25d Skew Norm / 5d Delta | 0.2120 / 0.2004 |
| 25d Call Wing (Spread / OI) | 66.67% / 1799.0 |
| 25d Put Wing (Spread / OI) | 61.68% / 5182.0 |
| Risk Note |  | convexity_gate: spread 110.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.15%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 73.84% | 6.15 | 2.528 | 8.11% | 0.1197 | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRUS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (0.33) while the share price fell 1.4% on Dec 14
- **[medium] `price_sentiment_divergence`:** SWKS price down 3.7% with lower than average volume (2.24M vs 3.81M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SWKS surged to 461% of volume, well above its 20-day avg of 27%

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
