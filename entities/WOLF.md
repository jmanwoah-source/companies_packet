---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -90.43
quant_composite_score: 4.79
market_cap: 1626209997.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.81
s5_sv_pct: 51.74
s5_dtc: 10.6
s5_pc_vol: 0.302
s5_em_5d_pct: 12.3
s5_div: -0.019
s5_wc_mat: 0.751
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: ac22cdf2076d89fe71ffd05faa55d2c55f900ebbbaadb919efa874d9a890dd82
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -90.43 / 4.79 |
| Market Cap | $1.63B (Sweet Spot $2B-$80B: No) |
| Price | 30.35 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.062 / 1.333 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9788 / 1.4654 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 11.57% / 442 / 57 |
| 25d Skew Norm / 5d Delta | 0.0265 / 0.0375 |
| 25d Call Wing (Spread / OI) | 25.83% / 6.0 |
| 25d Put Wing (Spread / OI) | 20.69% / 212.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.05%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-23 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 15214 chars / No |
| Primary Risk | No severe bear trap. $1.5B DoD loan and Chapter 11 emergence provide liquidity cushion. AltmanZ low but debt restructured. No fortress FCF yet. |
| Tribunal Summary | PUT thesis supported by AltmanZ 0.51 and historical distress. However, $1.5B DoD commitment and recent Chapter 11 emergence create a MODERATE floor. Revenue beat ($155M) and AI/data center demand tailwinds mitigate immediate collapse risk. Watch for loan closing delays. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.81 | 51.74% | 10.6 | 0.3021 | 12.3% | -0.0186 | 0.751 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NVTS]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** WOLF price down 7.2% with lower than average volume (2.03M vs 3.21M average, 0.6x), weak move that may not be sustainable
- **[high] `analyst_called_it`:** WOLF rose 60.0% over the 5 sessions to Dec 17. Christopher Rolland at Susquehanna raised its price target to $25 on Oct 21, 50 days before the move began. Of the 1 firm that published a price target on WOLF in the 90 days before the move, 1 had revised upward, 0 had revised downward and 0 left targets unchanged.
- **[high] `mention_anomaly`:** WOLF experiencing extreme mention volume spike: 90 mentions (5.1σ above its recent baseline)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
