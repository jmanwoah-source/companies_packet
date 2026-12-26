---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -68.81
quant_composite_score: 15.6
market_cap: 3556072766.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.68
s5_sv_pct: 44.87
s5_dtc: 2.56
s5_pc_vol: 0.294
s5_em_5d_pct: 15.19
s5_div: 0.184
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 9693b5b48b1830a0e26fb452b46df204c473e9a0af10e919965ab4e7c7b3f622
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.81 / 15.60 |
| Market Cap | $3.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.76 |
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

- Earnings: 2027-01-07 (days: 12, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.05%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.68 | 44.87% | 2.56 | 0.2945 | 15.19% | 0.1843 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $49.12 was 317% above APLD's recorded price of $11.76 (17 analysts)
- **[medium] `sentiment_price_divergence`:** APLD sentiment reads bearish (-0.30) while the share price rose 8.4% on Dec 23
- **[high] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 100th percentile of its 1-year range (1.06): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
