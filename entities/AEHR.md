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
s5_d30: 5.53
s5_sv_pct: 41.56
s5_dtc: 1.39
s5_pc_vol: 0.29
s5_em_5d_pct: 14.91
s5_div: 0.285
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6fa9d72b16f1e9b5d194c1f1c40fb2d6ee700dd7a8cc5b3846276381f5340545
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
| IV 45d / RV 20d / Vol Ratio | 1.0703 / 1.7373 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 50.47% / 10 / 49 |
| 25d Skew Norm / 5d Delta | 0.0496 / -0.1329 |
| 25d Call Wing (Spread / OI) | 71.26% / 0.0 |
| 25d Put Wing (Spread / OI) | 53.66% / 0.0 |
| Risk Note |  | convexity_gate: spread 50.5%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 41.56% | 1.39 | 0.2904 | 14.91% | 0.2852 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 104% above AEHR's $57.18 price on Dec 4 (5 analysts)
- **[medium] `price_sentiment_divergence`:** AEHR price up 6.2% with lower than average volume (1.70M vs 2.42M average, 0.7x), weak move that may not be sustainable
- **[medium] `options_oi_wall_concentration`:** AEHR has a large put open-interest wall at the $7.50 strike for 2027-01-15: 13,131 contracts, 23% of all put open interest. Large walls often act as reference levels into expiry.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
