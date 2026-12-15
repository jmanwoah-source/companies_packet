---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 37.06
quant_composite_score: 68.53
market_cap: 185150962014.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.7
s5_sv_pct: 44.29
s5_dtc: 1.84
s5_pc_vol: 0.411
s5_em_5d_pct: 9.28
s5_div: -0.004
s5_wc_mat: 0.826
s5_updated: "2026-12-15"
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
wiki_state_hash: af8ac5c5920f4fffa202b7dcd3882a6fa1c5f6f2a43a6dbb11a3d88d89878764
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 37.06 / 68.53 |
| Market Cap | $185.15B (Sweet Spot $2B-$80B: No) |
| Price | 142.10 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.628 / 0.297 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7058 / 0.9200 / 0.767 |
| Primary 0.45d Spread / OI / DTE | 17.50% / 1458 / 31 |
| 25d Skew Norm / 5d Delta | 0.0750 / -0.0298 |
| 25d Call Wing (Spread / OI) | 54.81% / 333.0 |
| 25d Put Wing (Spread / OI) | 29.89% / 379.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.67%), QTUM (0.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.7 | 44.29% | 1.84 | 0.4107 | 9.28% | -0.0044 | 0.826 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]], [[FORM]], [[LRCX]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** KLAC 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.00 was 55% above KLAC's recorded price of $135.30 (26 analysts)
- **[medium] `price_sentiment_divergence`:** KLAC price down 4.8% with significantly lower volume (0 vs 11.57M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
