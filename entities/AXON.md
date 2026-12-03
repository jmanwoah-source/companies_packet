---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -27.0
quant_composite_score: 36.5
market_cap: 29599157796.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.31
s5_sv_pct: 59.2
s5_dtc: 2.36
s5_pc_vol: 1.653
s5_em_5d_pct: 8.25
s5_div: 0.065
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 42a66ef36c260dba2e5b22921814760ed8da337533e09877ce7065b470334b13
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.00 / 36.50 |
| Market Cap | $29.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 363.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.459 / 0.694 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5877 / 0.9875 / 0.595 |
| Primary 0.45d Spread / OI / DTE | 35.00% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0669 / -0.0137 |
| 25d Call Wing (Spread / OI) | 68.31% / 0.0 |
| 25d Put Wing (Spread / OI) | 56.34% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-22 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 1000% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=67 B=53 C=65 fin={'total': 56, 'adjusted': 56, 'data_coverage': 1.0, 'sub_scores': {'revenue_growth_20': 20, 'margin_profile_20': 0, 'balance_sheet_20': 20, 'cash_liquidity_20': 8, 'profitability_20': 8}, 'gap_bands': []} mc=24485998563 kill=10% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.31 | 59.2% | 2.36 | 1.6527 | 8.25% | 0.0654 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $541.32 sat 52% above AXON's price of $354.95 when this signal was computed (19 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXON rose 25% to 5.12M shares (6.6% of float, ~2.4 days to cover)
- **[medium] `options_oi_wall_concentration`:** AXON has a large call open-interest wall at the $470 strike for 2027-01-15: 10,125 contracts, 22% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
