---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -82.68
quant_composite_score: 8.66
market_cap: 19515680080.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.07
s5_sv_pct: 68.06
s5_dtc: 4.38
s5_pc_vol: 2.852
s5_em_5d_pct: 7.7
s5_div: 0.394
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 47cd9374b9fcd8691bab252d67f5f7fcd75011db02f1deb50fe8ebd49baed99f
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.68 / 8.66 |
| Market Cap | $19.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 190.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.022 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5834 / 0.5457 / 1.069 |
| Primary 0.45d Spread / OI / DTE | 49.66% / 23 / 58 |
| 25d Skew Norm / 5d Delta | 0.1135 / 0.0080 |
| 25d Call Wing (Spread / OI) | 90.23% / 159.0 |
| 25d Put Wing (Spread / OI) | 61.73% / 27.0 |
| Risk Note |  | convexity_gate: spread 49.7%; OI 23 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.07 | 68.06% | 4.38 | 2.8522 | 7.7% | 0.3937 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.75 was 72% above FTAI's recorded price of $189.78 (12 analysts)
- **[medium] `price_sentiment_divergence`:** FTAI price down 2.3% with lower than average volume (968.65K vs 1.42M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.4% with significantly lower volume (0 vs 1.46M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
