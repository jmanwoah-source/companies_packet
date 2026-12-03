---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -83.91
quant_composite_score: 8.05
market_cap: 998230387.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.33
s5_sv_pct: 43.07
s5_dtc: 9.72
s5_pc_vol: 0.556
s5_em_5d_pct: 13.81
s5_div: 0.269
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: e5061ee42ee802af0c0c27cc7c625bd646e7b936a5d85f9d5108cb78d494ba2e
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.91 / 8.05 |
| Market Cap | $998.2M (Sweet Spot $2B-$80B: No) |
| Price | 18.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.133 / 1.168 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9687 / 1.3316 / 0.727 |
| Primary 0.45d Spread / OI / DTE | 179.39% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.1431 / -0.2540 |
| 25d Call Wing (Spread / OI) | 198.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 198.88% / 0.0 |
| Risk Note |  | convexity_gate: spread 179.4%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.33 | 43.07% | 9.72 | 0.5556 | 13.81% | 0.2687 | None |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** WOLF price down 4.2% with lower than average volume (1.96M vs 2.77M average, 0.7x), weak move that may not be sustainable
- **[medium] `options_oi_wall_concentration`:** WOLF has a large put open-interest wall at the $20 strike for 2026-12-18: 11,187 contracts, 17% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 sits 28% above current price $18.63 for WOLF (2 analysts)
<!-- STAGE5_END -->
