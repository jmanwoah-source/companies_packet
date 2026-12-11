---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -83.89
quant_composite_score: 8.05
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
s5_d30: 10.44
s5_sv_pct: 51.17
s5_dtc: 3.62
s5_pc_vol: 0.251
s5_em_5d_pct: 14.91
s5_div: 0.224
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 4b8980980d75799c3b206ad1df1324c43dd4a224450aca6334ec4ec400dd0bda
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -83.89 / 8.05 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.018 / 1.053 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 142.86% / 6995.0 |
| 25d Put Wing (Spread / OI) | 150.00% / 1648.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 51.17% | 3.62 | 0.251 | 14.91% | 0.224 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 28% above FLNC's recorded price of $5.04 (20 analysts)
- **[medium] `price_sentiment_divergence`:** FLNC price down 7.9% with lower than average volume (6.63M vs 12.13M average, 0.5x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 154% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
