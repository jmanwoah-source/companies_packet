---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.88
quant_composite_score: 11.06
market_cap: 5921027806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 54.32
s5_dtc: 6.9
s5_pc_vol: 0.446
s5_em_5d_pct: 8.8
s5_div: -0.021
s5_wc_mat: 0.027
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ec4c475fbe4343ae9c8c3ed439c1463ca17d11f37fd835534e8aa8156221577e
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.88 / 11.06 |
| Market Cap | $5.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 191.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.176 / 1.062 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6046 / 0.7842 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 33.17% / 41 / 32 |
| 25d Skew Norm / 5d Delta | 0.1465 / 0.0733 |
| 25d Call Wing (Spread / OI) | 57.89% / 33.0 |
| 25d Put Wing (Spread / OI) | 74.78% / 10.0 |
| Risk Note |  | convexity_gate: spread 33.2%; OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.69%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 54.32% | 6.9 | 0.4457 | 8.8% | -0.0214 | 0.027 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PI surged to 128% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (1.00) while the share price fell 2.6% on Dec 9
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio fell to the 1st percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
