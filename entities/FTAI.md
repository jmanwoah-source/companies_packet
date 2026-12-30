---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -80.93
quant_composite_score: 9.53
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
s5_d30: -5.53
s5_sv_pct: 68.17
s5_dtc: 4.0
s5_pc_vol: 1.564
s5_em_5d_pct: 7.77
s5_div: -0.357
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b6aa89e696af417005d1eb9751a2e59f3fe9e518a04892386aaf9a1a7f9953f5
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.93 / 9.53 |
| Market Cap | $20.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 200.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.068 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5487 / 0.5339 / 1.028 |
| Primary 0.45d Spread / OI / DTE | 61.65% / 37 / 51 |
| 25d Skew Norm / 5d Delta | 0.0782 / -0.0349 |
| 25d Call Wing (Spread / OI) | 100.00% / 166.0 |
| 25d Put Wing (Spread / OI) | 95.52% / 641.0 |
| Risk Note |  | convexity_gate: spread 61.7%; OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 68.17% | 4.0 | 1.564 | 7.77% | -0.357 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.75 was 65% above FTAI's recorded price of $196.91 (12 analysts)
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (1.00) while the share price fell 2.2% on Dec 29
- **[medium] `price_sentiment_divergence`:** FTAI price down 2.2% with significantly lower volume (0 vs 1.32M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
