---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -86.98
quant_composite_score: 6.51
market_cap: 998230387.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -4.01
s5_sv_pct: 57.91
s5_dtc: 9.72
s5_pc_vol: 0.295
s5_em_5d_pct: 14.64
s5_div: 0.401
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/approved
- liquidity/normal
- action/clean_short
wiki_state_hash: 5046657edd4bb729ab0bd2ccdcf60405d80c2d57ad6ff63a0acbff7916f5acff
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -86.98 / 6.51 |
| Market Cap | $998.2M (Sweet Spot $2B-$80B: No) |
| Price | 18.63 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.035 / 1.168 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9525 / 1.2724 / 0.749 |
| Primary 0.45d Spread / OI / DTE | 11.06% / 712 / 45 |
| 25d Skew Norm / 5d Delta | 0.0519 / N/A |
| 25d Call Wing (Spread / OI) | 19.57% / 1248.0 |
| 25d Put Wing (Spread / OI) | 8.29% / 1954.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 57.91% | 9.72 | 0.2955 | 14.64% | 0.4011 | None |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** WOLF has a large put open-interest wall at the $20 strike for 2026-12-18: 11,187 contracts, 17% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 sits 28% above current price $18.63 for WOLF (2 analysts)
- **[medium] `price_sentiment_divergence`:** WOLF price up 3.8% with lower than average volume (1.62M vs 2.56M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
