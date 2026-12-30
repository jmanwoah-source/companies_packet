---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -59.0
quant_composite_score: 20.5
market_cap: 66074615641.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.04
s5_sv_pct: 46.95
s5_dtc: 3.44
s5_pc_vol: 0.346
s5_em_5d_pct: 3.78
s5_div: 0.36
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: fcc542dcab7816cd180325dbd7d18d40d6c9d6b19217920ae23401a43400e7c0
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.00 / 20.50 |
| Market Cap | $66.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 174.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.263 / 0.839 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3234 / 0.3253 / 0.994 |
| Primary 0.45d Spread / OI / DTE | 19.67% / 25 / 51 |
| 25d Skew Norm / 5d Delta | 0.0482 / -0.0742 |
| 25d Call Wing (Spread / OI) | 35.71% / 26.0 |
| 25d Put Wing (Spread / OI) | 18.18% / 15.0 |
| Risk Note |  | convexity_gate: spread 19.7%; OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.04 | 46.95% | 3.44 | 0.3462 | 3.78% | 0.3597 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 29% above DLR's recorded price of $171.59 (33 analysts)
- **[medium] `price_sentiment_divergence`:** DLR price down 2.3% with significantly lower volume (0 vs 2.19M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bearish (-0.52) while the share price rose 0.6% on Dec 28
<!-- STAGE5_END -->
