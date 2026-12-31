---
ticker: RDNT
name: "RadNet, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -63.8
quant_composite_score: 18.1
market_cap: 4958879451.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.77
s5_sv_pct: 45.25
s5_dtc: 12.47
s5_pc_vol: 6.088
s5_em_5d_pct: 8.18
s5_div: null
s5_wc_mat: 0.986
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 1c245ba7d84b7263cb7c9f0626ecbc0195bfac086b65a29e47efe29b3675d731
---

# RadNet, Inc. (RDNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -63.80 / 18.10 |
| Market Cap | $4.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.95 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.082 / 0.723 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4854 / 0.4031 / 1.204 |
| Primary 0.45d Spread / OI / DTE | 22.86% / 1 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 22.9%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-03-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.77 | 45.25% | 12.47 | 6.0882 | 8.18% | None | 0.986 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.13 was 60% above RDNT's recorded price of $59.09 (8 analysts)
- **[medium] `options_skew_extreme`:** RDNT 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** RDNT put/call volume ratio reached the 98th percentile of its 1-year range (6.09): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.986)
- [MODIFIED] ITEM 1A. Risk Factors For information about the risks and uncertainties related to our business, please see the risk factors described in our Annual Report. The risks described in our Annual Report ar
<!-- STAGE5_END -->
