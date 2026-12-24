---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -84.09
quant_composite_score: 7.95
market_cap: 19515680080.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.14
s5_sv_pct: 70.6
s5_dtc: 4.38
s5_pc_vol: 0.581
s5_em_5d_pct: 7.22
s5_div: 0.096
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a8e70134c740f668c340bea03fe009a1ff298e42617c2e449c4b19a66f5dd855
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.09 / 7.95 |
| Market Cap | $19.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 190.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.021 / 1.061 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5596 / 0.5367 / 1.043 |
| Primary 0.45d Spread / OI / DTE | 21.58% / 23 / 57 |
| 25d Skew Norm / 5d Delta | 0.1131 / 0.0076 |
| 25d Call Wing (Spread / OI) | 42.20% / 160.0 |
| 25d Put Wing (Spread / OI) | 58.97% / 27.0 |
| Risk Note |  | convexity_gate: spread 21.6%; OI 23 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.14 | 70.6% | 4.38 | 0.5814 | 7.22% | 0.0962 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.75 was 63% above FTAI's recorded price of $199.61 (12 analysts)
- **[medium] `price_sentiment_divergence`:** FTAI price up 5.2% with significantly lower volume (0 vs 1.44M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FTAI price down 2.3% with lower than average volume (968.65K vs 1.42M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
