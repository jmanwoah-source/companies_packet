---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 71.43
quant_composite_score: 85.71
market_cap: 1468550741.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 51.07
s5_dtc: 2.16
s5_pc_vol: 0.342
s5_em_5d_pct: 15.87
s5_div: -0.34
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b58d0402c5ca7e5e86523fc537d9a76678c2a1c69e2f4c739fffc382ff8fcda3
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.43 / 85.71 |
| Market Cap | $1.47B (Sweet Spot $2B-$80B: No) |
| Price | 44.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.826 / 0.065 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1378 / 1.5255 / 0.746 |
| Primary 0.45d Spread / OI / DTE | 15.69% / 259 / 31 |
| 25d Skew Norm / 5d Delta | 0.0856 / 0.0795 |
| 25d Call Wing (Spread / OI) | 37.97% / 405.0 |
| 25d Put Wing (Spread / OI) | 19.51% / 1421.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-14 (days: 30, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 51.07% | 2.16 | 0.3424 | 15.87% | -0.3401 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ACMR]], [[FORM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 170% above AEHR's recorded price of $43.27 (5 analysts)
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** AEHR price down 3.4% with significantly lower volume (968.23K vs 1.98M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
