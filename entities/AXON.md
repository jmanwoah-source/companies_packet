---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -47.19
quant_composite_score: 26.4
market_cap: 29897201478.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.41
s5_sv_pct: 72.24
s5_dtc: 2.36
s5_pc_vol: 1.396
s5_em_5d_pct: 8.8
s5_div: 0.132
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: a926d8ea6b1d23bcb2388731ec9794e2c0e94a941f50821e205e4ac4e7079f3a
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.19 / 26.40 |
| Market Cap | $29.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 367.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.308 / 0.744 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5988 / 0.5509 / 1.087 |
| Primary 0.45d Spread / OI / DTE | 33.83% / 162 / 37 |
| 25d Skew Norm / 5d Delta | 0.0513 / -0.0297 |
| 25d Call Wing (Spread / OI) | 87.76% / 60.0 |
| 25d Put Wing (Spread / OI) | 56.06% / 122.0 |
| Risk Note |  | convexity_gate: spread 33.8% |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.41 | 72.24% | 2.36 | 1.3958 | 8.8% | 0.1315 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $527.21 was 32% above AXON's recorded price of $397.42 (19 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AXON surged to 252% of volume, well above its 20-day avg of 27%
- **[medium] `short_interest_spike`:** Short interest in AXON rose 25% to 5.12M shares (6.6% of float, ~2.4 days to cover)
<!-- STAGE5_END -->
