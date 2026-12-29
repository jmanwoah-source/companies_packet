---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 86.07
quant_composite_score: 93.03
market_cap: 1662695904.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 42.38
s5_dtc: 3.11
s5_pc_vol: 0.46
s5_em_5d_pct: 13.4
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 37b8a8a3b0e1ad57ad4d6bf75e2c95762208c3c23dc3e3781206020b0a1afe76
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
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 1.102 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0425 / 1.2047 / 0.865 |
| Primary 0.45d Spread / OI / DTE | 10.75% / 55 / 52 |
| 25d Skew Norm / 5d Delta | 0.0625 / N/A |
| 25d Call Wing (Spread / OI) | 35.05% / 125.0 |
| 25d Put Wing (Spread / OI) | 15.00% / 99.0 |
| Risk Note |  | convexity_gate: OI 55 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-14 (days: 16, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 42.38% | 3.11 | 0.4601 | 13.4% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 132% above AEHR's recorded price of $50.23 (5 analysts)
- **[medium] `options_oi_wall_concentration`:** AEHR has a large put open-interest wall at the $7.50 strike for 2027-01-15: 13,136 contracts, 25% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** AEHR price down 3.7% with lower than average volume (770.03K vs 1.52M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
