---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -76.62
quant_composite_score: 11.69
market_cap: 998230387.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -22.4
s5_sv_pct: 38.23
s5_dtc: 9.72
s5_pc_vol: 0.222
s5_em_5d_pct: 13.88
s5_div: 0.269
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 1cb2af0314dc5b579f9c9f37e6f074729fd74a0e86c81ef159e813ea490bdbff
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -76.62 / 11.69 |
| Market Cap | $998.2M (Sweet Spot $2B-$80B: No) |
| Price | 18.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.170 / 1.029 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9798 / 1.3299 / 0.737 |
| Primary 0.45d Spread / OI / DTE | 54.46% / 0 / 49 |
| 25d Skew Norm / 5d Delta | -0.0059 / -0.1168 |
| 25d Call Wing (Spread / OI) | 82.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 64.12% / 0.0 |
| Risk Note |  | convexity_gate: spread 54.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -3.0 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate bear-trap risk: Post-bankruptcy 'fresh start' balance sheet and $1.5B DoD backstop provide a structural floor, mitigating pure distress risk despite low AltmanZ. |
| Tribunal Summary | Wolfspeed is a distressed asset that has already undergone Chapter 11 restructuring. The thesis relies on operational execution post-restructuring. The $1.5B DoD loan and emerging from bankruptcy provide a significant 'floor' against total insolvency, reducing the probability of a catastrophic free-fall compared to a standard distressed equity. However, the stock remains highly speculative with mi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.4 | 38.23% | 9.72 | 0.2217 | 13.88% | 0.2687 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** WOLF rose 23.3% over the 5 sessions to Dec 3. Christopher Rolland at Susquehanna raised its price target to $25 on Oct 21, 35 days before the move began. Of the 1 firm that published a price target on WOLF in the 90 days before the move, 1 had revised upward, 0 had revised downward and 0 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** WOLF price up 3.6% with lower than average volume (1.62M vs 2.80M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** WOLF price down 4.2% with lower than average volume (1.96M vs 2.77M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
