---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: GOLDEN
net_score: 88.76
quant_composite_score: 94.38
market_cap: 4071788014.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.76
s5_sv_pct: 44.73
s5_dtc: 3.05
s5_pc_vol: 0.205
s5_em_5d_pct: 11.82
s5_div: 0.217
s5_wc_mat: 0.727
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2d9c83e27ca7e9a3ca3c9c8089ffa219170abd158d7ebdedb209d3e16058a9b5
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 88.76 / 94.38 |
| Market Cap | $4.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.332 / 0.133 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8770 / 1.2302 / 0.713 |
| Primary 0.45d Spread / OI / DTE | 22.09% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0231 / -0.1070 |
| 25d Call Wing (Spread / OI) | 51.95% / 0.0 |
| 25d Put Wing (Spread / OI) | 21.85% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (4.39%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-04 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with zero customer concentration (null) and no backlog. Thesis relies entirely on regulatory milestones and future capex execution. High binary risk of delay or cost overrun without binding contracts. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.92) masks lack of commercial traction. No revenue, no customers, no backlog. Call thesis depends on successful execution of Aurora-Idaho build and regulatory approvals, which are binary and unproven at scale. Thin short wing exacerbates gamma risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.76 | 44.73% | 3.05 | 0.2048 | 11.82% | 0.217 | 0.727 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 was 143% above OKLO's $22.72 price on Dec 4 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 2nd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** OKLO 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri
<!-- STAGE5_END -->
