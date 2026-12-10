---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -43.45
quant_composite_score: 28.27
market_cap: 87085603920.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 48.92
s5_dtc: 2.4
s5_pc_vol: 0.963
s5_em_5d_pct: 3.65
s5_div: 0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: dca863249bbfb7fa228844eed9ccdb413f380596f9c0550cf342ce7758e4f7e0
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.45 / 28.27 |
| Market Cap | $87.09B (Sweet Spot $2B-$80B: No) |
| Price | 187.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.296 / 0.692 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2598 / 0.2721 / 0.955 |
| Primary 0.45d Spread / OI / DTE | 24.76% / 3837 / 36 |
| 25d Skew Norm / 5d Delta | 0.1597 / N/A |
| 25d Call Wing (Spread / OI) | 38.96% / 1656.0 |
| 25d Put Wing (Spread / OI) | 17.28% / 221.0 |
| Risk Note |  | convexity_gate: spread 24.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.23%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 48.92% | 2.4 | 0.9626 | 3.65% | 0.0148 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 206% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.71) while the share price fell 0.9% on Dec 9
- **[medium] `price_sentiment_divergence`:** AMT price up 2.1% with significantly lower volume (0 vs 2.46M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
