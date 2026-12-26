---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 46.14
quant_composite_score: 73.07
market_cap: 12695844411.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 76.97
s5_dtc: 3.47
s5_pc_vol: 0.273
s5_em_5d_pct: 3.85
s5_div: 0.185
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6288f5501e9084242b8ab455b54fa2fe59c5073c10084fb7038aa4e7b771c2d9
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.14 / 73.07 |
| Market Cap | $12.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 322.18 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.533 / 0.109 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4045 / 0.2714 / 1.490 |
| Primary 0.45d Spread / OI / DTE | 17.56% / 10 / 57 |
| 25d Skew Norm / 5d Delta | 0.1201 / -0.0906 |
| 25d Call Wing (Spread / OI) | 29.73% / 1.0 |
| 25d Put Wing (Spread / OI) | 42.42% / 0.0 |
| Risk Note |  | convexity_gate: OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.03%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13140 chars / No |
| Customer Concentration | 100.0% |
| Primary Risk | No bull traps. Strong backlog ($86B), raised guidance, margin inflection. AltmanZ 2.94 is acceptable for defense prime. 100% Govt concentration is structural, not a churn risk. |
| Tribunal Summary | Thesis holds. Defense prime with 100% gov revenue is standard. Key risk is political budget cuts, not operational. Q3 results beat, guidance raised, margins improving. AltmanZ 2.94 is safe. Thin short wing is a liquidity risk, not a fundamental kill. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 76.97% | 3.47 | 0.2734 | 3.85% | 0.1852 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 38% of volume, well above its 20-day avg of 24%
- **[medium] `options_skew_extreme`:** HII 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** HII shows unusual volume drop: 172.93K vs 387.37K average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
