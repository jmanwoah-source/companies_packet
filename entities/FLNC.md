---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -85.59
quant_composite_score: 7.21
market_cap: 1043951793.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.26
s5_sv_pct: 54.61
s5_dtc: 3.62
s5_pc_vol: 0.675
s5_em_5d_pct: 15.05
s5_div: 0.38
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1ba3f38ae9e560887901e3fdec9c39b38317da6134fe7921ba11035b56b3e1f5
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -85.59 / 7.21 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.016 / 1.102 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 6992.0 |
| 25d Put Wing (Spread / OI) | 142.86% / 1647.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.26 | 54.61% | 3.62 | 0.6748 | 15.05% | 0.3802 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 154% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** FLNC price up 6.5% with lower than average volume (8.82M vs 12.04M average, 0.7x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 96% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
