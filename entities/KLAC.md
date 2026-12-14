---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 37.06
quant_composite_score: 68.53
market_cap: 185150962014.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.4
s5_sv_pct: 47.55
s5_dtc: 1.84
s5_pc_vol: 0.847
s5_em_5d_pct: 9.28
s5_div: -0.223
s5_wc_mat: 0.826
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 8bce52133a9e8514e8ffe6d45250e4e2080d903e528925dd67140804e4982cc4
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
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.628 / 0.297 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7395 / 0.9107 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 44.81% / 597 / 32 |
| 25d Skew Norm / 5d Delta | 0.0700 / -0.1279 |
| 25d Call Wing (Spread / OI) | 136.00% / 561.0 |
| 25d Put Wing (Spread / OI) | 14.29% / 375.0 |
| Risk Note |  | convexity_gate: spread 44.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.67%), QTUM (0.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.4 | 47.55% | 1.84 | 0.8472 | 9.28% | -0.2234 | 0.826 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on KLAC surged to 13% of volume, well above its 20-day avg of 9%
- **[medium] `analyst_target_divergence`:** Analyst mean target $212.12 was 49% above KLAC's recorded price of $142.10 (26 analysts)
- **[medium] `options_pc_ratio_extreme`:** KLAC put/call volume ratio fell to the 2nd percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
