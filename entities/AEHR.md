---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 65.97
quant_composite_score: 82.98
market_cap: 1468550741.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 11.59
s5_sv_pct: 60.47
s5_dtc: 2.16
s5_pc_vol: 0.585
s5_em_5d_pct: 15.26
s5_div: -0.359
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 016171deb9b95d34ea22d7e1c4cc3098fafe5976b04595069cf8f9e00566b2e0
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.97 / 82.98 |
| Market Cap | $1.47B (Sweet Spot $2B-$80B: No) |
| Price | 44.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.796 / 0.123 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9650 / 1.5423 / 0.626 |
| Primary 0.45d Spread / OI / DTE | 23.53% / 1 / 43 |
| 25d Skew Norm / 5d Delta | 0.1779 / 0.1506 |
| 25d Call Wing (Spread / OI) | 53.85% / 10.0 |
| 25d Put Wing (Spread / OI) | 56.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.5%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-14 (days: 28, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.59 | 60.47% | 2.16 | 0.5848 | 15.26% | -0.3595 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 140% above AEHR's recorded price of $48.63 (5 analysts)
- **[medium] `price_sentiment_divergence`:** AEHR price up 12.2% with significantly lower volume (0 vs 1.79M average, 0.0x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** AEHR shows unusual volume drop: 767.27K vs 1.89M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
