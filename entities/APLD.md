---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -73.09
quant_composite_score: 13.46
market_cap: 3710290208.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -42.54
s5_sv_pct: 53.38
s5_dtc: 2.44
s5_pc_vol: 0.406
s5_em_5d_pct: 15.74
s5_div: 0.249
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 063220072c4c62ea92fce7c77a2d23f844c3dee21d142e329c92e351d7419183
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.09 / 13.46 |
| Market Cap | $3.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.27 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.271 / 1.062 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9560 / 1.1083 / 0.863 |
| Primary 0.45d Spread / OI / DTE | 41.90% / 408 / 58 |
| 25d Skew Norm / 5d Delta | 0.0904 / 0.1417 |
| 25d Call Wing (Spread / OI) | 16.95% / 557.0 |
| 25d Put Wing (Spread / OI) | 30.19% / 614.0 |
| Risk Note |  | convexity_gate: spread 41.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-07 (days: 15, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.06%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -42.54 | 53.38% | 2.44 | 0.4055 | 15.74% | 0.2486 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $49.12 was 359% above APLD's recorded price of $10.68 (17 analysts)
- **[medium] `price_sentiment_divergence`:** APLD price down 6.2% with significantly lower volume (0 vs 28.09M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 99th percentile of its 1-year range (0.77): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
