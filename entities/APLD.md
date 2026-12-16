---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -66.58
quant_composite_score: 16.71
market_cap: 3224958848.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 35.23
s5_sv_pct: 31.11
s5_dtc: 2.44
s5_pc_vol: 0.287
s5_em_5d_pct: 17.25
s5_div: 0.256
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: f8bdb9f6e2a95380ee33bce30cd152080270995f1d1202afefd7fce75115b565
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.58 / 16.71 |
| Market Cap | $3.22B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.319 / 1.002 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1526 / 1.3892 / 0.830 |
| Primary 0.45d Spread / OI / DTE | 14.08% / 7218 / 30 |
| 25d Skew Norm / 5d Delta | 0.1190 / 0.1324 |
| 25d Call Wing (Spread / OI) | 55.32% / 2549.0 |
| 25d Put Wing (Spread / OI) | 73.50% / 828.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 21, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 35.23 | 31.11% | 2.44 | 0.2875 | 17.25% | 0.2555 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.71 was 408% above APLD's recorded price of $10.37 (17 analysts)
- **[medium] `options_skew_extreme`:** APLD 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** APLD price down 3.0% with significantly lower volume (0 vs 29.20M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
