---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -23.95
quant_composite_score: 38.03
market_cap: 9770912775.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.45
s5_sv_pct: 45.32
s5_dtc: 2.3
s5_pc_vol: 3.037
s5_em_5d_pct: 12.44
s5_div: -0.096
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a47421a64c1e99f2a4c854cb5a0b3e90eb1d02e37dba6f4677a65d2e302b9b2c
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.95 / 38.03 |
| Market Cap | $9.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.472 / 0.680 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8689 / 1.2495 / 0.695 |
| Primary 0.45d Spread / OI / DTE | 26.75% / 317 / 30 |
| 25d Skew Norm / 5d Delta | 0.1451 / 0.0374 |
| 25d Call Wing (Spread / OI) | 103.03% / 205.0 |
| 25d Put Wing (Spread / OI) | 43.14% / 534.0 |
| Risk Note |  | convexity_gate: spread 26.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.94%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.45 | 45.32% | 2.3 | 3.037 | 12.44% | -0.0956 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $188.63 was 76% above SMTC's recorded price of $107.16 (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** SMTC put/call volume ratio reached the 98th percentile of its 1-year range (3.04): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** SMTC 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
