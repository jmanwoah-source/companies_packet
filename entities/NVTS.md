---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -57.96
quant_composite_score: 21.02
market_cap: 1875772395.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 38.35
s5_dtc: 3.47
s5_pc_vol: 0.223
s5_em_5d_pct: 13.47
s5_div: 0.059
s5_wc_mat: 0.876
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e4b3eb1fa0717e269091f9206dc4a80131fe247cd499e92b7c112500d4f3b073
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.96 / 21.02 |
| Market Cap | $1.88B (Sweet Spot $2B-$80B: No) |
| Price | 6.96 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.286 / 0.848 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8829 / 1.2862 / 0.686 |
| Primary 0.45d Spread / OI / DTE | 17.60% / 28 / 43 |
| 25d Skew Norm / 5d Delta | 0.0684 / N/A |
| 25d Call Wing (Spread / OI) | 34.48% / 28.0 |
| 25d Put Wing (Spread / OI) | 34.48% / 36.0 |
| Risk Note |  | convexity_gate: OI 28 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 38.35% | 3.47 | 0.2227 | 13.47% | 0.0592 | 0.876 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.96 was 72% above NVTS's recorded price of $6.92 (8 analysts)
- **[medium] `mentions_3std_deviation`:** NVTS Mentions is significantly above, 3.1 standard deviations above baseline (current: 29.00, baseline: 6.88)
- **[medium] `mention_anomaly`:** NVTS experiencing significant mention volume spike: 29 mentions (2.6σ above its recent baseline)

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
