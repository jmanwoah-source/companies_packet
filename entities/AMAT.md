---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 89.94
quant_composite_score: 94.97
market_cap: 255220937669.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 34.83
s5_sv_pct: 21.72
s5_dtc: 1.83
s5_pc_vol: 1.108
s5_em_5d_pct: 8.87
s5_div: -0.132
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/skew_extreme
wiki_state_hash: d5c80a5887ab6694053aa46914b5fb88698e36470128ec3b9ff0127a422be11f
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 89.94 / 94.97 |
| Market Cap | $255.22B (Sweet Spot $2B-$80B: No) |
| Price | 321.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.336 / 0.087 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6366 / 1.0901 / 0.584 |
| Primary 0.45d Spread / OI / DTE | 20.09% / 5 / 49 |
| 25d Skew Norm / 5d Delta | 0.0862 / -0.0591 |
| 25d Call Wing (Spread / OI) | 40.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 37.21% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.1%; OI 5 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.83 | 21.72% | 1.83 | 1.1081 | 8.87% | -0.1321 | 0.0 |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** AMAT is trending bearish with a -5.7% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $553.60 was 60% above AMAT's $344.08 price on Dec 4 (35 analysts)
- **[medium] `price_sentiment_divergence`:** AMAT price up 3.9% with lower than average volume (5.70M vs 8.63M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
