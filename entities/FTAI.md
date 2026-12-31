---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -79.37
quant_composite_score: 10.32
market_cap: 20463648820.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.49
s5_sv_pct: 62.96
s5_dtc: 4.0
s5_pc_vol: 0.352
s5_em_5d_pct: 7.97
s5_div: -0.379
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: f7b324e2414fe7668e76b2661a8aea5909adb9da45ab716aa34e73730a5492e4
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.37 / 10.32 |
| Market Cap | $20.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 200.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.064 / 0.983 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6064 / 0.5375 / 1.128 |
| Primary 0.45d Spread / OI / DTE | 24.22% / 19 / 50 |
| 25d Skew Norm / 5d Delta | 0.0369 / N/A |
| 25d Call Wing (Spread / OI) | 55.12% / 38.0 |
| 25d Put Wing (Spread / OI) | 92.31% / 222.0 |
| Risk Note |  | convexity_gate: spread 24.2%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.49 | 62.96% | 4.0 | 0.3522 | 7.97% | -0.3788 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.75 was 69% above FTAI's recorded price of $193.32 (12 analysts)
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (1.00) while the share price fell 1.8% on Dec 30
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (1.00) while the share price fell 2.2% on Dec 29
<!-- STAGE5_END -->
