---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -76.65
quant_composite_score: 11.68
market_cap: 18348870660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -27.08
s5_sv_pct: 72.2
s5_dtc: 4.38
s5_pc_vol: 0.525
s5_em_5d_pct: 9.01
s5_div: -0.001
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: c0781951b3e44185ee99a432054afbc42b7c6d1458384254ade07cd665d7ba8a
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.65 / 11.68 |
| Market Cap | $18.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.115 / 0.975 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6752 / 0.7426 / 0.909 |
| Primary 0.45d Spread / OI / DTE | 33.04% / 77 / 30 |
| 25d Skew Norm / 5d Delta | -0.0133 / -0.0529 |
| 25d Call Wing (Spread / OI) | 50.47% / 674.0 |
| 25d Put Wing (Spread / OI) | 60.87% / 106.0 |
| Risk Note |  | convexity_gate: spread 33.0%; OI 77 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -27.08 | 72.2% | 4.38 | 0.5252 | 9.01% | -0.0014 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $334.58 was 89% above FTAI's recorded price of $176.31 (12 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on FTAI surged to 32% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** FTAI price down 3.6% with lower than average volume (997.99K vs 1.46M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
