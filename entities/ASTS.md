---
ticker: ASTS
name: "AST SpaceMobile, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -41.94
quant_composite_score: 29.03
market_cap: 9793431322.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.16
s5_sv_pct: 61.47
s5_dtc: 3.74
s5_pc_vol: 1.273
s5_em_5d_pct: 14.23
s5_div: 0.108
s5_wc_mat: 0.742
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 35aa233f25948b9e8dd975523832b3e5d33c7f3bf3c27217899dc5fdac0086da
---

# AST SpaceMobile, Inc. (ASTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -41.94 / 29.03 |
| Market Cap | $9.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.381 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8785 / 0.9843 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 51.20% / 68 / 42 |
| 25d Skew Norm / 5d Delta | 0.1326 / N/A |
| 25d Call Wing (Spread / OI) | 93.21% / 21.0 |
| 25d Put Wing (Spread / OI) | 44.32% / 3.0 |
| Risk Note |  | convexity_gate: spread 51.2%; OI 68 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.16 | 61.47% | 3.74 | 1.2731 | 14.23% | 0.1082 | 0.742 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IRDM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.68 was 114% above ASTS's recorded price of $25.96 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** ASTS put/call volume ratio reached the 98th percentile of its 1-year range (1.27): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ASTS price up 12.8% with significantly lower volume (0 vs 14.01M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.742)
- [MODIFIED] Item 1A. Risk Factors. For a detailed discussion of the risks and uncertainties related to our business, please refer to the section titled “Risk Factors” in our Annual Report on Form 10-K for the yea
- [MODIFIED] We rely on third parties to launch our satellites. If we fail to find third parties to launch our satellites or if the third parties fail to perform or delay their performance, the SpaceMobile Service
<!-- STAGE5_END -->
