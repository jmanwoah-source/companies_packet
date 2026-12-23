---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 70.83
quant_composite_score: 85.42
market_cap: 2526984040.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.22
s5_sv_pct: 60.96
s5_dtc: 6.98
s5_pc_vol: 0.0
s5_em_5d_pct: 5.98
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a98e1ed70686e0d6f0bc04aefdece5aa6e895dc447e2cd47599244836169aaf1
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.83 / 85.42 |
| Market Cap | $2.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.892 / 0.141 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6519 / 0.7841 / 0.831 |
| Primary 0.45d Spread / OI / DTE | 92.54% / 1 / 58 |
| 25d Skew Norm / 5d Delta | -0.0425 / N/A |
| 25d Call Wing (Spread / OI) | 105.62% / 1.0 |
| 25d Put Wing (Spread / OI) | 160.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 92.5%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.22 | 60.96% | 6.98 | 0.0 | 5.98% | -0.003 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]], [[NVTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 35% above POWI's recorded price of $43.23 (4 analysts)
- **[medium] `options_skew_extreme`:** POWI 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** POWI price down 6.1% with significantly lower volume (0 vs 759.67K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
