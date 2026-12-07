---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 86.81
quant_composite_score: 93.4
market_cap: 255220937669.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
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
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0225dca416731e18dc64bc047b7e101b1d9df759ab317114ecdcf1030f5e88aa
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 86.81 / 93.40 |
| Market Cap | $255.22B (Sweet Spot $2B-$80B: No) |
| Price | 321.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.267 / 0.140 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6735 / 0.9890 / 0.681 |
| Primary 0.45d Spread / OI / DTE | 23.68% / 3 / 46 |
| 25d Skew Norm / 5d Delta | 0.1210 / 0.0522 |
| 25d Call Wing (Spread / OI) | 35.75% / 1.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 1.0 |
| Risk Note |  | convexity_gate: spread 23.7%; OI 3 < 100 |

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
