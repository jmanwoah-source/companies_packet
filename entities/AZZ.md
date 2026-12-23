---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 59.08
quant_composite_score: 79.54
market_cap: 3790321076.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.48
s5_sv_pct: 34.71
s5_dtc: 3.26
s5_pc_vol: 9.0
s5_em_5d_pct: 6.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: a921ad732737ca1b344a7f8264b1172371c75a474282161672c3bc455571afcc
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.08 / 79.54 |
| Market Cap | $3.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.654 / 0.077 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3700 / 0.3173 / 1.166 |
| Primary 0.45d Spread / OI / DTE | 53.97% / 209 / 58 |
| 25d Skew Norm / 5d Delta | 0.1151 / 0.0507 |
| 25d Call Wing (Spread / OI) | 110.08% / 19.0 |
| 25d Put Wing (Spread / OI) | 76.69% / 3.0 |
| Risk Note |  | convexity_gate: spread 54.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 14, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-21 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14003 chars / No |
| Primary Risk | No explicit thesis-breaking red flags. Strong earnings beat and raised guidance support bullish setup. |
| Tribunal Summary | Strong Q2 results (+16.7% sales) and raised guidance support CALL thesis. Risks include winter seasonality and substrate lead times, but backlog remains steady. No dilution or churn detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.48 | 34.71% | 3.26 | 9.0 | 6.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 28% above AZZ's recorded price of $126.13 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AZZ sentiment reads bullish (0.63) while the share price fell 0.5% on Dec 22
- **[medium] `options_pc_ratio_extreme`:** AZZ put/call volume ratio reached the 96th percentile of its 1-year range (9.00): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
