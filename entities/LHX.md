---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 65.33
quant_composite_score: 82.67
market_cap: 50302200150.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.27
s5_sv_pct: 40.87
s5_dtc: 2.39
s5_pc_vol: 0.187
s5_em_5d_pct: 3.99
s5_div: 0.128
s5_wc_mat: 0.981
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 82b75de032c1fc9a96f2efd1b435ec8cd28cb16e5303359902eff6044600215c
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.33 / 82.67 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 270.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.823 / 0.159 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2826 / 0.3002 / 0.942 |
| Primary 0.45d Spread / OI / DTE | 19.05% / 239 / 38 |
| 25d Skew Norm / 5d Delta | -0.0471 / -0.1472 |
| 25d Call Wing (Spread / OI) | 35.29% / 519.0 |
| 25d Put Wing (Spread / OI) | 27.85% / 210.0 |
| Risk Note |  | convexity_gate: spread 19.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.26%), JEDI (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.27 | 40.87% | 2.39 | 0.1871 | 3.99% | 0.1281 | 0.981 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.43 was 25% above LHX's recorded price of $264.15 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 181% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.62) while the share price fell 0.8% on Dec 7

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
