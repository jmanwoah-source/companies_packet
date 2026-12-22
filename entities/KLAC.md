---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 60.57
quant_composite_score: 80.29
market_cap: 199118719317.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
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
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 30fb13b77e07c1882329e0fd04c4ad1b07eab22f4d96316c588109d1f199e25c
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.57 / 80.29 |
| Market Cap | $199.12B (Sweet Spot $2B-$80B: No) |
| Price | 152.82 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.802 / 0.205 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5938 / 0.8811 / 0.674 |
| Primary 0.45d Spread / OI / DTE | 15.73% / 2076 / 59 |
| 25d Skew Norm / 5d Delta | 0.0938 / -0.0957 |
| 25d Call Wing (Spread / OI) | 18.49% / 404.0 |
| 25d Put Wing (Spread / OI) | 6.90% / 354.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 44, tag: CLEAN_WINDOW)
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
