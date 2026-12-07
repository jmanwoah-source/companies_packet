---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 79.68
quant_composite_score: 89.84
market_cap: 255220937669.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.91
s5_sv_pct: 24.28
s5_dtc: 1.83
s5_pc_vol: 1.512
s5_em_5d_pct: 9.35
s5_div: -0.036
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: d2e0ac203cd7cf23c1ed8d09b554d7d129d4eb345fe4fbc72f6235a693fe1835
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 79.68 / 89.84 |
| Market Cap | $255.22B (Sweet Spot $2B-$80B: No) |
| Price | 321.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 1.154 / 0.228 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6835 / 0.9742 / 0.702 |
| Primary 0.45d Spread / OI / DTE | 7.94% / 605 / 39 |
| 25d Skew Norm / 5d Delta | 0.1184 / 0.0496 |
| 25d Call Wing (Spread / OI) | 22.84% / 613.0 |
| 25d Put Wing (Spread / OI) | 7.93% / 595.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (4.06%), QTUM (0.91%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.91 | 24.28% | 1.83 | 1.5121 | 9.35% | -0.0362 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $553.60 was 72% above AMAT's recorded price of $321.60 (35 analysts)
- **[high] `trending_stock_bearish`:** AMAT is trending bearish with a -5.7% price move and negative sentiment shift
- **[medium] `price_sentiment_divergence`:** AMAT price up 3.9% with lower than average volume (5.70M vs 8.63M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
