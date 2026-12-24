---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -68.82
quant_composite_score: 15.59
market_cap: 3710290208.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.14
s5_sv_pct: 53.03
s5_dtc: 2.44
s5_pc_vol: 1.062
s5_em_5d_pct: 15.67
s5_div: 0.199
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 991f02a6ceec51a8c75df3e9ba97c5f57ff0cbfe7da21064360c921eda7389dd
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.82 / 15.59 |
| Market Cap | $3.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.27 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.239 / 0.957 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0012 / 1.0754 / 0.931 |
| Primary 0.45d Spread / OI / DTE | 12.10% / 447 / 57 |
| 25d Skew Norm / 5d Delta | 0.0368 / 0.0881 |
| 25d Call Wing (Spread / OI) | 4.20% / 692.0 |
| 25d Put Wing (Spread / OI) | 6.83% / 624.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-07 (days: 14, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.14 | 53.03% | 2.44 | 1.0623 | 15.67% | 0.1994 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $49.12 was 324% above APLD's recorded price of $11.58 (17 analysts)
- **[medium] `sentiment_price_divergence`:** APLD sentiment reads bearish (-0.30) while the share price rose 8.4% on Dec 23
- **[high] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 100th percentile of its 1-year range (1.06): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
