---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -69.63
quant_composite_score: 15.18
market_cap: 18247413519.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.33
s5_sv_pct: 38.05
s5_dtc: 2.76
s5_pc_vol: 0.229
s5_em_5d_pct: 9.35
s5_div: 0.088
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: a3e26821f090dd77ab95c6d1ee13cde2688b305f97a287b8bb7a5f5f34834f5d
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.63 / 15.18 |
| Market Cap | $18.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.68 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.191 / 0.922 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7942 / 0.7678 / 1.034 |
| Primary 0.45d Spread / OI / DTE | 3.62% / 1987 / 53 |
| 25d Skew Norm / 5d Delta | 0.0434 / -0.0367 |
| 25d Call Wing (Spread / OI) | 8.51% / 3852.0 |
| 25d Put Wing (Spread / OI) | 7.31% / 2443.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.31%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.33 | 38.05% | 2.76 | 0.2288 | 9.35% | 0.0877 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.07 was 55% above SMCI's recorded price of $27.68 (15 analysts)
- **[medium] `volume_drop_anomaly`:** SMCI shows unusual volume drop: 14.64M vs 30.46M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** SMCI 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
