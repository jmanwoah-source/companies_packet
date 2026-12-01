---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: MIRAGE_SHORT
net_score: -86.52
quant_composite_score: 6.74
market_cap: 1042989334.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 56.74
s5_sv_pct: 50.11
s5_dtc: 4.97
s5_pc_vol: 0.37
s5_em_5d_pct: 15.6
s5_div: 0.199
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/mirage_short
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: a2595caea55db58bdc05a9e5d56c4bb6fd23c11b2d38c523a9860207ad6e2015
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -86.52 / 6.74 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.066 / 1.182 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9812 / 1.3365 / 0.734 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 1195 / 45 |
| 25d Skew Norm / 5d Delta | 0.0064 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 5230.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 6677.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -8, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.06%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7220 chars / No |
| Primary Risk | No fortress balance sheet, interim management, weak fundamentals confirm distress. No bear trap signals. |
| Tribunal Summary | Interim leadership and zero Piotroski score indicate severe operational fragility. No evidence of turnaround or cash fortress. High distress supports PUT thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 56.74 | 50.11% | 4.97 | 0.3696 | 15.6% | 0.1994 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-0.67) while the share price rose 1.5% on Nov 30
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-0.29) while the share price rose 10.0% on Nov 27
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 sits 36% above current price $4.72 for FLNC (20 analysts)
<!-- STAGE5_END -->
