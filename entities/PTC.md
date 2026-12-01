---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 2.65
quant_composite_score: 51.32
market_cap: 21384406050.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 50.29
s5_sv_pct: 37.57
s5_dtc: 2.03
s5_pc_vol: 0.509
s5_em_5d_pct: 1.79
s5_div: -0.22
s5_wc_mat: 0.741
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/early_inst_bull
- signal/filing_risk
wiki_state_hash: 0aec6c8045820dce651950418f6a52185bcc1015f66c9e3575c2be26389020e4
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.65 / 51.32 |
| Market Cap | $21.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.85 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.495 / 0.472 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (2.14%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 50.29 | 37.57% | 2.03 | 0.5091 | 1.79% | -0.2203 | 0.741 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** PTC shows unusual volume drop: 726.50K vs 1.58M average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `sec_filing_risk_change`:** PTC heavily rewrote the Risk Factors section in its new 10-K (filed 2026-11-20) vs the prior 10-K; change score 0.74 on a 0 to 1 scale
- **[high] `company_kpi_trend`:** PTC: EPS (Diluted) down 50.0% year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
