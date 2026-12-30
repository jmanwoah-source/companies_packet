---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 63.37
quant_composite_score: 81.69
market_cap: 3772965852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 47.9
s5_dtc: 4.5
s5_pc_vol: null
s5_em_5d_pct: 6.46
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: eb07382ebba2ec4c4ed52e034adf95b7c0d93ed8dbf38692f46e78069943dec9
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.37 / 81.69 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.671 / 0.036 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3880 / 0.3097 / 1.253 |
| Primary 0.45d Spread / OI / DTE | 70.83% / 209 / 51 |
| 25d Skew Norm / 5d Delta | -0.0222 / -0.1755 |
| 25d Call Wing (Spread / OI) | 88.24% / 2.0 |
| 25d Put Wing (Spread / OI) | 106.25% / 3.0 |
| Risk Note |  | convexity_gate: spread 70.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 7, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 47.9% | 4.5 | None | 6.46% | None | 0.0 |

### PRO Anomalies
- **[medium] `earnings_upcoming`:** AZZ Inc. (AZZ) reports earnings on 2027-01-06 (after close). Estimated EPS: $1.88 (Q3 2027)
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 29% above AZZ's recorded price of $125.43 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AZZ sentiment reads bullish (0.50) while the share price fell 0.9% on Dec 29
<!-- STAGE5_END -->
