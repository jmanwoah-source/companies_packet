---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -84.61
quant_composite_score: 7.7
market_cap: 18319214680.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -9.54
s5_sv_pct: 65.83
s5_dtc: 3.29
s5_pc_vol: 0.075
s5_em_5d_pct: 8.87
s5_div: -0.088
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 1bfde1d463fa23657f4b4729a2ae3b6a91252b1f35a1a9546c48b632ca277a02
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -84.61 / 7.70 |
| Market Cap | $18.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.035 / 1.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6478 / 0.8711 / 0.744 |
| Primary 0.45d Spread / OI / DTE | 56.00% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0823 / 0.0665 |
| 25d Call Wing (Spread / OI) | 91.89% / 0.0 |
| 25d Put Wing (Spread / OI) | 89.23% / 0.0 |
| Risk Note |  | convexity_gate: spread 56.0%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 65.83% | 3.29 | 0.075 | 8.87% | -0.0877 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 85% above FTAI's recorded price of $179.14 (12 analysts)
- **[medium] `mention_anomaly`:** FTAI experiencing significant mention volume spike: 24 mentions (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.7% with significantly lower volume (449.07K vs 1.49M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
