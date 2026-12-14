---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -84.18
quant_composite_score: 7.91
market_cap: 18348870660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 66.75
s5_dtc: 4.38
s5_pc_vol: 0.18
s5_em_5d_pct: 8.32
s5_div: -0.25
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d63f0363be1423342c6a0012916831a60991e616375df564f206c7b016e2506d
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.18 / 7.91 |
| Market Cap | $18.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.078 / 1.121 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6103 / 0.7608 / 0.802 |
| Primary 0.45d Spread / OI / DTE | 21.15% / 472 / 32 |
| 25d Skew Norm / 5d Delta | -0.0048 / -0.0073 |
| 25d Call Wing (Spread / OI) | 89.01% / 256.0 |
| 25d Put Wing (Spread / OI) | 44.44% / 106.0 |
| Risk Note |  | convexity_gate: spread 21.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13860 chars / No |
| Primary Risk | Fortress balance sheet (Z=4.50) and management explicitly guiding for substantial EBITDA/FCF growth in 2027, creating a fundamental floor and contradicting the distress/short thesis. |
| Tribunal Summary | FTAI is not distressed. AltmanZ 4.50 indicates fortress balance sheet. Management explicitly guides for 'substantial step up' in EBITDA and 'confident' FCF growth for 2027, citing operating leverage and inventory on hand. This fundamental improvement and liquidity strength pose a severe bear-trap risk for a PUT, as the stock may re-rate higher on earnings growth rather than collapse on distress. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 66.75% | 4.38 | 0.18 | 8.32% | -0.25 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $334.58 was 86% above FTAI's recorded price of $179.43 (12 analysts)
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (0.93) while the share price fell 6.1% on Dec 10
- **[medium] `price_sentiment_divergence`:** FTAI price down 6.1% with significantly lower volume (0 vs 1.55M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
