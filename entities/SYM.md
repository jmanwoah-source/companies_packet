---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 87.9
quant_composite_score: 93.95
market_cap: 23958740545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 51.66
s5_dtc: 11.47
s5_pc_vol: 0.641
s5_em_5d_pct: 8.66
s5_div: -0.222
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 91cd1338d6ce4ff5beafc5e426b5877fc68b0945c265e22c1a1933aa7a523b89
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 87.90 / 93.95 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.266 / 0.101 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6501 / 0.7167 / 0.907 |
| Primary 0.45d Spread / OI / DTE | 50.00% / 728 / 39 |
| 25d Skew Norm / 5d Delta | -0.0117 / 0.1251 |
| 25d Call Wing (Spread / OI) | 123.40% / 347.0 |
| 25d Put Wing (Spread / OI) | 43.90% / 226.0 |
| Risk Note |  | convexity_gate: spread 50.0% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.56%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 51.66% | 11.47 | 0.6415 | 8.66% | -0.2222 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.59 was 44% above SYM's recorded price of $39.30 (16 analysts)
- **[medium] `sentiment_price_divergence`:** SYM sentiment reads bearish (-0.50) while the share price rose 2.6% on Dec 2
- **[medium] `analyst_reaction`:** After the Nov 23 print (after close), 3 of 13 covering firms moved in the five sessions that followed: 2 raised their target (Needham's James Ricchiuti to $65, Oppenheimer's Colin Rusch to $87), 1 lowered its target (Keybanc's Ken Newman to $58). 10 firms have not published since.
<!-- STAGE5_END -->
