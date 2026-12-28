---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 86.07
quant_composite_score: 93.03
market_cap: 1662695904.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 39.68
s5_dtc: 3.11
s5_pc_vol: 0.359
s5_em_5d_pct: 12.44
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 14323a008fd5495284a89cffe045b30421a59700141e8d2e2aa769d331c6d2b9
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 86.07 / 93.03 |
| Market Cap | $1.66B (Sweet Spot $2B-$80B: No) |
| Price | 50.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.102 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0391 / 1.2128 / 0.857 |
| Primary 0.45d Spread / OI / DTE | 29.79% / 68 / 53 |
| 25d Skew Norm / 5d Delta | 0.0616 / N/A |
| 25d Call Wing (Spread / OI) | 19.85% / 128.0 |
| 25d Put Wing (Spread / OI) | 17.48% / 126.0 |
| Risk Note |  | convexity_gate: spread 29.8%; OI 68 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-14 (days: 17, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 39.68% | 3.11 | 0.3592 | 12.44% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 130% above AEHR's recorded price of $50.70 (5 analysts)
- **[medium] `price_sentiment_divergence`:** AEHR price down 3.7% with lower than average volume (770.03K vs 1.52M average, 0.5x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
