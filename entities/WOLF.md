---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -86.73
quant_composite_score: 6.63
market_cap: 1440816699.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 51.55
s5_dtc: 13.23
s5_pc_vol: 0.232
s5_em_5d_pct: 12.85
s5_div: 0.253
s5_wc_mat: 0.751
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 5ed768bb638511127bfbbff5e4f8609a7af8c29253750bef038734f73780b95c
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.73 / 6.63 |
| Market Cap | $1.44B (Sweet Spot $2B-$80B: No) |
| Price | 26.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.073 / 1.197 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0263 / 1.4638 / 0.701 |
| Primary 0.45d Spread / OI / DTE | 18.53% / 615 / 52 |
| 25d Skew Norm / 5d Delta | 0.0199 / -0.0066 |
| 25d Call Wing (Spread / OI) | 33.96% / 190.0 |
| 25d Put Wing (Spread / OI) | 13.78% / 226.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.82%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-23 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 15214 chars / No |
| Primary Risk | No severe bear trap. $1.5B DoD loan and Chapter 11 emergence provide liquidity cushion. AltmanZ low but debt restructured. No fortress FCF yet. |
| Tribunal Summary | PUT thesis supported by AltmanZ 0.51 and historical distress. However, $1.5B DoD commitment and recent Chapter 11 emergence create a MODERATE floor. Revenue beat ($155M) and AI/data center demand tailwinds mitigate immediate collapse risk. Watch for loan closing delays. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 51.55% | 13.23 | 0.2324 | 12.85% | 0.2531 | 0.751 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 1.21M vs 3.22M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** WOLF sentiment reads bullish (0.60) while the share price fell 1.0% on Dec 24
- **[high] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 878.60K vs 3.17M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
