---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -89.2
quant_composite_score: 5.4
market_cap: 1440816699.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.78
s5_sv_pct: 55.56
s5_dtc: 13.23
s5_pc_vol: 0.617
s5_em_5d_pct: 12.92
s5_div: 0.0
s5_wc_mat: 0.751
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
wiki_state_hash: ba40f4a95a2b9f91e547a6970b7dd34af07c49404182a8ec5421af225a02804c
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -89.20 / 5.40 |
| Market Cap | $1.44B (Sweet Spot $2B-$80B: No) |
| Price | 26.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.101 / 1.317 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0030 / 1.4712 / 0.682 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 633 / 51 |
| 25d Skew Norm / 5d Delta | 0.0931 / 0.0666 |
| 25d Call Wing (Spread / OI) | 56.92% / 10.0 |
| 25d Put Wing (Spread / OI) | 26.74% / 226.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (0.82%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-30 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 57% / -8.0 |
| 10-K Corpus / Degraded | 15060 chars / No |
| Primary Risk | Bankruptcy restructuring (Chapter 11) and fresh start accounting create extreme equity dilution risk. Management spin of 'momentum' contradicts 10-K risk disclosures. High short interest (55%) supports PUT thesis. |
| Tribunal Summary | Bear trap risks are minimal. While management cites AI/EV demand tailwinds, the company is a post-bankruptcy entity with AltmanZ 0.46. The 'fortress' narrative is contradicted by the 10-K's explicit Chapter 11 history and fresh start accounting, which implies severe equity dilution. The PUT thesis is supported by structural distress, not just cyclical weakness. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.78 | 55.56% | 13.23 | 0.6172 | 12.92% | 0.0004 | 0.751 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** WOLF price down 3.9% with significantly lower volume (0 vs 3.24M average, 0.0x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 1.48M vs 3.24M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 1.21M vs 3.22M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
