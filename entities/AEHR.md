---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 84.51
quant_composite_score: 92.26
market_cap: 1468550741.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 56.76
s5_dtc: 2.16
s5_pc_vol: 0.696
s5_em_5d_pct: 15.94
s5_div: -0.398
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 82ad285ba0cb8a8eb8113bf0440f5c018e2e5795819ca9d8a9f69be39ac5f8b8
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.51 / 92.26 |
| Market Cap | $1.47B (Sweet Spot $2B-$80B: No) |
| Price | 44.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 1.053 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1164 / 1.4817 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 8.85% / 369 / 30 |
| 25d Skew Norm / 5d Delta | 0.0039 / -0.0234 |
| 25d Call Wing (Spread / OI) | 41.18% / 505.0 |
| 25d Put Wing (Spread / OI) | 63.64% / 1194.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-14 (days: 29, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15116 chars / No |
| Primary Risk | No bull traps. Fortress balance sheet, explosive growth, strong backlog. Thin short wing is structural risk, not fundamental failure. |
| Tribunal Summary | Thesis holds. Record revenue, B2B 1.4, AltmanZ 28.51. Risks: Thin short wing (liquidity), insider selling (EVP), sector cyclicality. No dilution/churn/inventory issues found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 56.76% | 2.16 | 0.6959 | 15.94% | -0.3984 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 169% above AEHR's recorded price of $43.36 (5 analysts)
- **[medium] `volume_drop_anomaly`:** AEHR shows unusual volume drop: 767.27K vs 1.89M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
