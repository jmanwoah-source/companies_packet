---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 8.87
quant_composite_score: 54.44
market_cap: 15671757608.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.74
s5_sv_pct: 55.5
s5_dtc: 3.55
s5_pc_vol: 6.923
s5_em_5d_pct: 5.16
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/retail_crowded
wiki_state_hash: 14bdd4e86a876e52140c7efb1ed72fa0f83cdaba5414b904c95dbcf10e085d4e
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.87 / 54.44 |
| Market Cap | $15.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 705.56 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.454 / 0.378 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4388 / 0.3638 / 1.206 |
| Primary 0.45d Spread / OI / DTE | 18.72% / 0 / 51 |
| 25d Skew Norm / 5d Delta | 0.0105 / 0.0300 |
| 25d Call Wing (Spread / OI) | 42.94% / 0.0 |
| 25d Put Wing (Spread / OI) | 31.41% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 21, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (1.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T13:02Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 95.6% |
| Primary Risk | Extreme structural dependency on a single sovereign customer (95.6% federal) with 53.6% concentrated in the Department of War, creating a binary kill vector if budgetary reallocation or debarment occurs, which cannot be de-risked by backlog due to the lack of commercial diversification. |
| Tribunal Summary | CACI is not a diversified tech firm but a leveraged bet on the U.S. federal defense budget, with 95.6% of revenue derived from the government and over half tied to the Department of War. The 10-K explicitly flags that changes in budgetary priorities, continuing resolutions, or debarment would materially and adversely affect the business, creating a single-point-of-failure risk that no amount of backlog can mitigate if the sovereign customer shifts spending. While the GFY27 PBR proposes increased defense spending, the reliance on annual appropriations and reconciliation bills introduces signifi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[SAIC]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.74 | 55.5% | 3.55 | 6.9231 | 5.16% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (1.00) while the share price fell 0.4% on Dec 28
- **[medium] `volume_drop_anomaly`:** CACI shows unusual volume drop: 113.22K vs 233.76K average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** CACI price down 2.6% with significantly lower volume (0 vs 234.17K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
