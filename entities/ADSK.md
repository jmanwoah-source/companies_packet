---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 9.38
quant_composite_score: 54.69
market_cap: 50304800000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.02
s5_sv_pct: 67.7
s5_dtc: 4.24
s5_pc_vol: 0.707
s5_em_5d_pct: 5.23
s5_div: -0.321
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c812145144819e392fa61315b63b2f4d39b88249faaad7404deccdd1a98db519
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.38 / 54.69 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 241.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.510 / 0.430 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4442 / 0.4002 / 1.110 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 209 / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 117.81% / 281.0 |
| Risk Note |  | convexity_gate: spread 66.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -17, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.02 | 67.7% | 4.24 | 0.7066 | 5.23% | -0.3212 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $308.42 was 33% above ADSK's recorded price of $230.95 (34 analysts)
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.50) while the share price fell 2.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ADSK price down 2.7% with lower than average volume (1.37M vs 2.00M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
