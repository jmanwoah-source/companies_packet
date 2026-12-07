---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 93.82
quant_composite_score: 96.91
market_cap: 1686636101.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 45.95
s5_dtc: 1.39
s5_pc_vol: 1.304
s5_em_5d_pct: 15.67
s5_div: 0.239
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a5c022ad69df151e347e62aee5dc0ad537cf0de2911510bdbd3cbb41bdf3cdc5
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.82 / 96.91 |
| Market Cap | $1.69B (Sweet Spot $2B-$80B: No) |
| Price | 51.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.482 / 0.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1058 / 1.6115 / 0.686 |
| Primary 0.45d Spread / OI / DTE | 36.00% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.0399 / -0.0528 |
| 25d Call Wing (Spread / OI) | 78.05% / 6.0 |
| 25d Put Wing (Spread / OI) | 43.90% / 5.0 |
| Risk Note |  | convexity_gate: spread 36.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 45.95% | 1.39 | 1.3039 | 15.67% | 0.2394 | None |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 127% above AEHR's recorded price of $51.43 (5 analysts)
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
