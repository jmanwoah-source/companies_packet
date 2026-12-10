---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 15.54
quant_composite_score: 57.77
market_cap: 189776478658.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.08
s5_sv_pct: 30.7
s5_dtc: 1.84
s5_pc_vol: 1.314
s5_em_5d_pct: 9.55
s5_div: -0.241
s5_wc_mat: 0.826
s5_updated: "2026-12-10"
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
wiki_state_hash: c8cf8fb9200c8270072b04d566b97326a6560db3f660630f2b9832e14ed8afe0
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.54 / 57.77 |
| Market Cap | $189.78B (Sweet Spot $2B-$80B: No) |
| Price | 145.65 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.511 / 0.378 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7538 / 0.9036 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 348 / 36 |
| 25d Skew Norm / 5d Delta | 0.1048 / 0.0688 |
| 25d Call Wing (Spread / OI) | 47.37% / 416.0 |
| 25d Put Wing (Spread / OI) | 18.18% / 485.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.66%), QTUM (0.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.08 | 30.7% | 1.84 | 1.3139 | 9.55% | -0.2413 | 0.826 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** KLAC sentiment reads bullish (0.06) while the share price fell 3.9% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KLAC surged to 69% of volume, well above its 20-day avg of 9%
- **[medium] `options_skew_extreme`:** KLAC 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
