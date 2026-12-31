---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -84.56
quant_composite_score: 7.72
market_cap: 1440816699.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.44
s5_sv_pct: 55.06
s5_dtc: 13.23
s5_pc_vol: 0.175
s5_em_5d_pct: 12.78
s5_div: 0.047
s5_wc_mat: 0.751
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: b494252ea9fff1f0ae4bb297964b91d0b746cb57d79bdad85c3052cfc624efbe
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.56 / 7.72 |
| Market Cap | $1.44B (Sweet Spot $2B-$80B: No) |
| Price | 26.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.152 / 1.206 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0355 / 1.4244 / 0.727 |
| Primary 0.45d Spread / OI / DTE | 8.00% / 644 / 50 |
| 25d Skew Norm / 5d Delta | 0.0493 / N/A |
| 25d Call Wing (Spread / OI) | 33.20% / 208.0 |
| 25d Put Wing (Spread / OI) | 18.34% / 225.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.44 | 55.06% | 13.23 | 0.1748 | 12.78% | 0.047 | 0.751 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** WOLF price up 6.3% with lower than average volume (2.57M vs 3.30M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** WOLF price down 3.9% with significantly lower volume (0 vs 3.24M average, 0.0x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** WOLF shows unusual volume drop: 1.48M vs 3.24M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
