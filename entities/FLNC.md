---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: MIRAGE_SHORT
net_score: -89.76
quant_composite_score: 5.12
market_cap: 1042989334.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.05
s5_sv_pct: 56.07
s5_dtc: 4.97
s5_pc_vol: 0.433
s5_em_5d_pct: 16.08
s5_div: 0.118
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 50ff8639780b1d2d648735f141b6717c9300f45d1725b04f05c21915d81a53fd
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -89.76 / 5.12 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 5.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | -0.010 / 1.231 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9398 / 1.2843 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 1103 / 46 |
| 25d Skew Norm / 5d Delta | 0.2919 / N/A |
| 25d Call Wing (Spread / OI) | 150.00% / 617.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 1633.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -7, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.05 | 56.07% | 4.97 | 0.4327 | 16.08% | 0.1182 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-0.29) while the share price rose 10.0% on Nov 27
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 sits 36% above current price $4.72 for FLNC (20 analysts)
- **[medium] `analyst_called_it`:** FLNC fell 26.1% over the 5 sessions to Nov 20. GLJ Research cut its price target to $12.89 on Aug 20, 85 days before the move began. Of the 15 firms that published a price target on FLNC in the 90 days before the move, 15 had revised downward, 0 had revised upward and 0 left targets unchanged.
<!-- STAGE5_END -->
