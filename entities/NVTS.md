---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.5
quant_composite_score: 44.25
market_cap: 1956624653.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.42
s5_sv_pct: 35.06
s5_dtc: 3.35
s5_pc_vol: 0.26
s5_em_5d_pct: 12.72
s5_div: 0.068
s5_wc_mat: 0.876
s5_updated: "2026-12-04"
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
wiki_state_hash: b8b2a24e68546d037025c6bd3f26d9d570c1bfa360254ae572206d5cb5b61f51
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.50 / 44.25 |
| Market Cap | $1.96B (Sweet Spot $2B-$80B: No) |
| Price | 7.26 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.599 / 0.698 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9480 / 1.5485 / 0.612 |
| Primary 0.45d Spread / OI / DTE | 15.00% / 20 / 49 |
| 25d Skew Norm / 5d Delta | -0.0572 / -0.2170 |
| 25d Call Wing (Spread / OI) | 154.93% / 1.0 |
| 25d Put Wing (Spread / OI) | 29.13% / 0.0 |
| Risk Note |  | convexity_gate: OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.42 | 35.06% | 3.35 | 0.2596 | 12.72% | 0.0681 | 0.876 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[POWI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.10 was 49% above NVTS's $8.74 price on Dec 4 (7 analysts)
- **[medium] `sentiment_price_divergence`:** NVTS sentiment reads bearish (-0.14) while the share price rose 5.9% on Dec 3
- **[medium] `price_sentiment_divergence`:** NVTS price up 5.9% with lower than average volume (9.80M vs 13.27M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
