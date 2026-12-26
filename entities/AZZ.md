---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 49.96
quant_composite_score: 74.98
market_cap: 3772965852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 26.06
s5_dtc: 4.5
s5_pc_vol: null
s5_em_5d_pct: 6.12
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 440841b22dfb651f5392626b697afbd6da7adc9b253dc0c9fd98dc52d3272f97
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.96 / 74.98 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.581 / 0.115 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3667 / 0.3172 / 1.156 |
| Primary 0.45d Spread / OI / DTE | 54.24% / 209 / 57 |
| 25d Skew Norm / 5d Delta | 0.1533 / 0.0889 |
| 25d Call Wing (Spread / OI) | 98.04% / 19.0 |
| 25d Put Wing (Spread / OI) | 106.25% / 3.0 |
| Risk Note |  | convexity_gate: spread 54.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 11, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 26.06% | 4.5 | None | 6.12% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 28% above AZZ's recorded price of $126.09 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AZZ sentiment reads bullish (0.75) while the share price fell 0.5% on Dec 24
- **[high] `volume_drop_anomaly`:** AZZ shows unusual volume drop: 60.31K vs 199.07K average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
