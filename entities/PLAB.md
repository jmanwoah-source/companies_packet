---
ticker: PLAB
name: "Photronics, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 55.23
quant_composite_score: 77.61
market_cap: 1117575258.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.06
s5_sv_pct: 65.47
s5_dtc: 2.58
s5_pc_vol: 0.82
s5_em_5d_pct: 5.84
s5_div: null
s5_wc_mat: 0.308
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 25cd8b4571c4a4ad62bb129a54e701e17dddf569e9cd511f50def10c75da6637
---

# Photronics, Inc. (PLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.23 / 77.61 |
| Market Cap | $1.12B (Sweet Spot $2B-$80B: No) |
| Price | 19.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.826 / 0.297 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4927 / 1.0637 / 0.463 |
| Primary 0.45d Spread / OI / DTE | 37.29% / 25 / 53 |
| 25d Skew Norm / 5d Delta | 0.0597 / 0.0397 |
| 25d Call Wing (Spread / OI) | 56.00% / 3.0 |
| 25d Put Wing (Spread / OI) | 72.73% / 120.0 |
| Risk Note |  | convexity_gate: spread 37.3%; OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.06 | 65.47% | 2.58 | 0.82 | 5.84% | None | 0.308 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in PLAB rose 37% to 6.14M shares (10.8% of float, ~2.6 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $28.00 was 47% above PLAB's recorded price of $19.02 (3 analysts)
- **[high] `volume_drop_anomaly`:** PLAB shows unusual volume drop: 373.59K vs 2.13M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
