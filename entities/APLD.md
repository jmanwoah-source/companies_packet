---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -76.78
quant_composite_score: 11.61
market_cap: 3224958848.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 22.45
s5_sv_pct: 34.34
s5_dtc: 2.44
s5_pc_vol: 0.202
s5_em_5d_pct: 16.29
s5_div: 0.222
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8b45328c065b63f10c92a2249609232d5c966c9b8ea380befb6df06c12e200c3
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.78 / 11.61 |
| Market Cap | $3.22B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.246 / 1.109 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0347 / 1.4146 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 73.13% / 7 / 43 |
| 25d Skew Norm / 5d Delta | 0.0735 / 0.0869 |
| 25d Call Wing (Spread / OI) | 41.38% / 13.0 |
| 25d Put Wing (Spread / OI) | 134.94% / 2.0 |
| Risk Note |  | convexity_gate: spread 73.1%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 20, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.19%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.45 | 34.34% | 2.44 | 0.2018 | 16.29% | 0.2219 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.53 was 359% above APLD's recorded price of $11.00 (17 analysts)
- **[medium] `sentiment_price_divergence`:** APLD sentiment reads bearish (-0.11) while the share price rose 6.1% on Dec 16
- **[medium] `options_pc_ratio_extreme`:** APLD put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
