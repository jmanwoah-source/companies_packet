---
ticker: ACLS
name: "Axcelis Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.2
quant_composite_score: 22.9
market_cap: 3273672200.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.51
s5_sv_pct: 77.58
s5_dtc: 5.08
s5_pc_vol: 0.102
s5_em_5d_pct: 8.18
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7caee1af3a7d9299318543c59328523d7f11024aa8123c8d65fa4f7443fd5142
---

# Axcelis Technologies, Inc. (ACLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.20 / 22.90 |
| Market Cap | $3.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.350 / 0.866 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6121 / 0.7268 / 0.842 |
| Primary 0.45d Spread / OI / DTE | 44.90% / 6 / 58 |
| 25d Skew Norm / 5d Delta | 0.1191 / 0.1095 |
| 25d Call Wing (Spread / OI) | 132.20% / 4.0 |
| 25d Put Wing (Spread / OI) | 81.76% / 1.0 |
| Risk Note |  | convexity_gate: spread 44.9%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AEHR]], [[AMAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.51 | 77.58% | 5.08 | 0.1023 | 8.18% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $128.33 was 32% above ACLS's recorded price of $96.61 (3 analysts)
- **[medium] `short_interest_spike`:** Short interest in ACLS rose 32% to 1.76M shares (5.8% of float, ~5.1 days to cover)
- **[medium] `options_skew_extreme`:** ACLS 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
