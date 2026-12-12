---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -82.0
quant_composite_score: 9.0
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
s5_d30: -18.22
s5_sv_pct: 75.52
s5_dtc: 4.38
s5_pc_vol: 0.932
s5_em_5d_pct: 9.21
s5_div: -0.238
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b0db662189a48bbb32123997553efaccff07ff0f055762c0f0c42e1fd133a49c
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.00 / 9.00 |
| Market Cap | $18.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.138 / 1.121 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5782 / 0.7740 / 0.747 |
| Primary 0.45d Spread / OI / DTE | 58.49% / 76 / 35 |
| 25d Skew Norm / 5d Delta | 0.0396 / -0.0427 |
| 25d Call Wing (Spread / OI) | 71.90% / 117.0 |
| 25d Put Wing (Spread / OI) | 50.98% / 1272.0 |
| Risk Note |  | convexity_gate: spread 58.5%; OI 76 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.22 | 75.52% | 4.38 | 0.9318 | 9.21% | -0.2378 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 87% above FTAI's recorded price of $177.56 (12 analysts)
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (0.93) while the share price fell 6.1% on Dec 10
- **[medium] `price_sentiment_divergence`:** FTAI price down 6.1% with significantly lower volume (0 vs 1.55M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
