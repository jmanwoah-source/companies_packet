---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -87.88
quant_composite_score: 6.06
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
s5_d30: 9.54
s5_sv_pct: 47.92
s5_dtc: 13.23
s5_pc_vol: 0.218
s5_em_5d_pct: 11.41
s5_div: 0.305
s5_wc_mat: 0.751
s5_updated: "2026-12-28"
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
wiki_state_hash: 90d0d0e6138aff211e21f5c3ff1a2acb9adc846fe0cfa8bb6cb866c3e022a6a9
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.88 / 6.06 |
| Market Cap | $1.44B (Sweet Spot $2B-$80B: No) |
| Price | 26.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.032 / 1.197 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9656 / 1.4641 / 0.659 |
| Primary 0.45d Spread / OI / DTE | 16.78% / 529 / 53 |
| 25d Skew Norm / 5d Delta | 0.0562 / -0.0118 |
| 25d Call Wing (Spread / OI) | 11.14% / 155.0 |
| 25d Put Wing (Spread / OI) | 23.33% / 212.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 47.92% | 13.23 | 0.2181 | 11.41% | 0.3055 | 0.751 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** WOLF sentiment reads bullish (0.60) while the share price fell 1.0% on Dec 24
- **[high] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 878.60K vs 3.17M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** WOLF price down 7.2% with lower than average volume (2.03M vs 3.21M average, 0.6x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
