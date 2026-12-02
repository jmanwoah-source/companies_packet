---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -25.46
quant_composite_score: 37.27
market_cap: 29599157796.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.42
s5_sv_pct: 63.38
s5_dtc: 2.36
s5_pc_vol: 0.723
s5_em_5d_pct: 8.45
s5_div: 0.01
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 09e7acff8502f8b7d7e6f6e865efd844efa4c707ce2490c31fecdb58c0faec62
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -25.46 / 37.27 |
| Market Cap | $29.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 363.48 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.383 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.42 | 63.38% | 2.36 | 0.7225 | 8.45% | 0.0103 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $541.32 sits 54% above current price $351.44 for AXON (19 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXON rose 25% to 5.12M shares (6.6% of float, ~2.4 days to cover)
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.28) while the share price fell 4.1% on Dec 1
<!-- STAGE5_END -->
