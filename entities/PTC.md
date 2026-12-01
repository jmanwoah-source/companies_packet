---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -3.7
quant_composite_score: 48.15
market_cap: 21384406050.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 28.59
s5_dtc: 2.03
s5_pc_vol: 0.632
s5_em_5d_pct: 2.61
s5_div: -0.017
s5_wc_mat: 0.741
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 86ac8c76bfa4da01a1c431070ec9988f1ad400b900ef63591199e18ccbd63420
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -3.70 / 48.15 |
| Market Cap | $21.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.346 / 0.378 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.1176 / 0.0504 / 2.335 |
| Primary 0.45d Spread / OI / DTE | 154.55% / 1659 / 46 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 154.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (2.14%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 28.59% | 2.03 | 0.6316 | 2.61% | -0.0166 | 0.741 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** PTC shows unusual volume drop: 726.50K vs 1.58M average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `sec_filing_risk_change`:** PTC heavily rewrote the Risk Factors section in its new 10-K (filed 2026-11-20) vs the prior 10-K; change score 0.74 on a 0 to 1 scale
- **[high] `company_kpi_trend`:** PTC: EPS (Diluted) down 50.0% year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
