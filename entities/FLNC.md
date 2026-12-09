---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -83.93
quant_composite_score: 8.04
market_cap: 1043951793.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.73
s5_sv_pct: 45.95
s5_dtc: 4.97
s5_pc_vol: 0.241
s5_em_5d_pct: 14.64
s5_div: 0.377
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ec2390d44d4eb569595dc38da27d2886f0a856bd4e925a75cd580db06db3a578
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -83.93 / 8.04 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.018 / 1.054 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0738 / 1.1559 / 0.929 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 1253 / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 54.55% / 6635.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.07%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7220 chars / No |
| Primary Risk | No fortress balance sheet, interim management, weak fundamentals confirm distress. No bear trap signals. |
| Tribunal Summary | Interim leadership and zero Piotroski score indicate severe operational fragility. No evidence of turnaround or cash fortress. High distress supports PUT thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.73 | 45.95% | 4.97 | 0.241 | 14.64% | 0.3772 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 96% of volume, well above its 20-day avg of 20%
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 25% above FLNC's recorded price of $5.14 (20 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 90% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
