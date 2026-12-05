---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -54.52
quant_composite_score: 22.74
market_cap: 1716502340.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.58
s5_sv_pct: 44.73
s5_dtc: 3.0
s5_pc_vol: 0.608
s5_em_5d_pct: 11.41
s5_div: 0.03
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f52792a16f89475907078269595472a9701e61b9b7abee806a5e038686878edc
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.52 / 22.74 |
| Market Cap | $1.72B (Sweet Spot $2B-$80B: No) |
| Price | 6.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.331 / 0.851 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8079 / 1.4606 / 0.553 |
| Primary 0.45d Spread / OI / DTE | 26.09% / 3 / 49 |
| 25d Skew Norm / 5d Delta | -0.2066 / N/A |
| 25d Call Wing (Spread / OI) | 127.27% / 0.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 0.0 |
| Risk Note |  | convexity_gate: spread 26.1%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.58 | 44.73% | 3.0 | 0.6083 | 11.41% | 0.0304 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 was 58% above RDW's $7.34 price on Dec 4 (10 analysts)
- **[medium] `analyst_called_it`:** RDW rose 20.3% over the 5 sessions to Dec 2. Mike Crawford at B.Riley Financial raised its price target to $15 on Nov 2, 22 days before the move began. Of the 3 firms that published a price target on RDW in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
