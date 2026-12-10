---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 67.03
quant_composite_score: 83.52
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
s5_d30: -28.1
s5_sv_pct: 35.91
s5_dtc: 2.16
s5_pc_vol: 0.387
s5_em_5d_pct: 15.74
s5_div: 0.487
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5657f03b6b5b784f7103565ac48964126b0debb483f653cf1c2c0142f53d2bbc
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.03 / 83.52 |
| Market Cap | $1.69B (Sweet Spot $2B-$80B: No) |
| Price | 51.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.712 / 0.022 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1834 / 1.5975 / 0.741 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 348 / 36 |
| 25d Skew Norm / 5d Delta | 0.0061 / -0.0435 |
| 25d Call Wing (Spread / OI) | 43.04% / 601.0 |
| 25d Put Wing (Spread / OI) | 17.72% / 1142.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.1 | 35.91% | 2.16 | 0.3872 | 15.74% | 0.4873 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AEHR sentiment reads bullish (0.29) while the share price fell 2.2% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 150% above AEHR's recorded price of $46.63 (5 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AEHR surged to 59% of volume, well above its 20-day avg of 20%

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
