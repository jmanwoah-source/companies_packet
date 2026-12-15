---
ticker: ACMR
name: "ACM Research, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 6.78
quant_composite_score: 53.39
market_cap: 2483739170.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 34.8
s5_dtc: 2.75
s5_pc_vol: 1.268
s5_em_5d_pct: 12.37
s5_div: -0.03
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4f5e15fe16f8f2e492e858bd06303829d3da261b3037baebb0513e36b32e43f8
---

# ACM Research, Inc. (ACMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 6.78 / 53.39 |
| Market Cap | $2.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.545 / 0.488 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8501 / 1.0450 / 0.814 |
| Primary 0.45d Spread / OI / DTE | 51.16% / 1143 / 31 |
| 25d Skew Norm / 5d Delta | 0.0347 / -0.0365 |
| 25d Call Wing (Spread / OI) | 87.18% / 522.0 |
| 25d Put Wing (Spread / OI) | 50.75% / 376.0 |
| Risk Note |  | convexity_gate: spread 51.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ACLS]], [[AEHR]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 34.8% | 2.75 | 1.2685 | 12.37% | -0.0303 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.10 was 156% above ACMR's recorded price of $36.35 (10 analysts)
- **[medium] `short_interest_spike`:** Short interest in ACMR rose 27% to 3.74M shares (6.4% of float, ~2.8 days to cover)
- **[medium] `options_skew_extreme`:** ACMR 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
