---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 73.42
quant_composite_score: 86.71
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
s5_d30: -8.15
s5_sv_pct: 29.74
s5_dtc: 1.39
s5_pc_vol: 0.396
s5_em_5d_pct: 16.15
s5_div: 0.564
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: dd843e0ce42bfc80ff5dea19841456845329283a44d323ee004bb1b4699265f0
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.42 / 86.71 |
| Market Cap | $1.69B (Sweet Spot $2B-$80B: No) |
| Price | 51.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.883 / 0.086 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0760 / 1.5651 / 0.688 |
| Primary 0.45d Spread / OI / DTE | 33.66% / 355 / 37 |
| 25d Skew Norm / 5d Delta | 0.1367 / 0.0871 |
| 25d Call Wing (Spread / OI) | 78.65% / 599.0 |
| 25d Put Wing (Spread / OI) | 27.78% / 1122.0 |
| Risk Note |  | convexity_gate: spread 33.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.15 | 29.74% | 1.39 | 0.3955 | 16.15% | 0.5639 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 was 170% above AEHR's recorded price of $43.29 (5 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AEHR surged to 89% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** AEHR sentiment reads bearish (-0.25) while the share price rose 2.1% on Dec 8

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
