---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -85.07
quant_composite_score: 7.46
market_cap: 18319214680.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 61.52
s5_dtc: 3.29
s5_pc_vol: 0.146
s5_em_5d_pct: 9.35
s5_div: 0.018
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 398913323e8833f497321ddeb910d848c55e4fae8066b038cdcc1eed5d7057f6
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.07 / 7.46 |
| Market Cap | $18.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.121 / 1.191 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6315 / 0.7977 / 0.792 |
| Primary 0.45d Spread / OI / DTE | 78.26% / 76 / 38 |
| 25d Skew Norm / 5d Delta | -0.0288 / -0.0446 |
| 25d Call Wing (Spread / OI) | 97.38% / 97.0 |
| 25d Put Wing (Spread / OI) | 94.92% / 96.0 |
| Risk Note |  | convexity_gate: spread 78.3%; OI 76 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 61.52% | 3.29 | 0.1462 | 9.35% | 0.0178 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 92% above FTAI's recorded price of $172.93 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FTAI surged to 262% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** FTAI price down 3.5% with significantly lower volume (0 vs 1.46M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
