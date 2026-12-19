---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.03
quant_composite_score: 76.01
market_cap: 199118719317.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.6
s5_sv_pct: 29.34
s5_dtc: 1.84
s5_pc_vol: 0.426
s5_em_5d_pct: 8.94
s5_div: 0.18
s5_wc_mat: 0.826
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7316bf8a36b2bb1be86a8418de7b591109b3f73f5959cddc2b357b5d3f9aafa1
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.03 / 76.01 |
| Market Cap | $199.12B (Sweet Spot $2B-$80B: No) |
| Price | 152.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.701 / 0.210 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6089 / 0.9662 / 0.630 |
| Primary 0.45d Spread / OI / DTE | 38.78% / 16 / 42 |
| 25d Skew Norm / 5d Delta | 0.0775 / N/A |
| 25d Call Wing (Spread / OI) | 47.62% / 6.0 |
| 25d Put Wing (Spread / OI) | 103.20% / 2.0 |
| Risk Note |  | convexity_gate: spread 38.8%; OI 16 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.58%), QTUM (0.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.6 | 29.34% | 1.84 | 0.4263 | 8.94% | 0.18 | 0.826 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ONTO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $207.96 was 37% above KLAC's recorded price of $151.30 (26 analysts)
- **[medium] `options_skew_extreme`:** KLAC 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** KLAC price up 7.4% with significantly lower volume (0 vs 11.09M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
