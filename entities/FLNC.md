---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -85.17
quant_composite_score: 7.42
market_cap: 1043951793.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.02
s5_sv_pct: 45.7
s5_dtc: 4.97
s5_pc_vol: 0.477
s5_em_5d_pct: 14.5
s5_div: 0.419
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: fcd22a0a139ecf2513e2d2a0c79e04ff5de48710a47ae937bb899c2dcc9d0104
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -85.17 / 7.42 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.016 / 1.089 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0732 / 1.1563 / 0.928 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 1248 / 38 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 133.33% / 6631.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 35.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -15, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.02 | 45.7% | 4.97 | 0.477 | 14.5% | 0.4194 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 90% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bullish (0.50) while the share price fell 4.0% on Dec 7
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 27% above FLNC's recorded price of $5.08 (20 analysts)
<!-- STAGE5_END -->
