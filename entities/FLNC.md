---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -77.69
quant_composite_score: 11.16
market_cap: 1043951793.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.09
s5_sv_pct: 50.85
s5_dtc: 4.97
s5_pc_vol: 0.15
s5_em_5d_pct: 15.05
s5_div: 0.349
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 974d446c94a2eafe33e74832d213b365cee1943ef801e901a8377f21af3c6b93
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -77.69 / 11.16 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.024 / 0.906 |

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

- Earnings: 2026-11-23 (days: -14, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.09 | 50.85% | 4.97 | 0.1498 | 15.05% | 0.3492 | None |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price down 5.1% with lower than average volume (8.02M vs 11.74M average, 0.7x), weak move that may not be sustainable
- **[high] `sentisense_score_3std_deviation`:** FLNC SentiSense Score is significantly above, 4.3 standard deviations above baseline (current: 30.54, baseline: -18.93)
- **[high] `company_kpi_trend`:** FLNC: Gross Profit Margin down 18.7 points year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)
<!-- STAGE5_END -->
