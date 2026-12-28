---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -58.08
quant_composite_score: 20.96
market_cap: 3556072766.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.03
s5_sv_pct: 44.87
s5_dtc: 2.56
s5_pc_vol: 0.294
s5_em_5d_pct: 15.19
s5_div: 0.148
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: eb768ae2ae9f6b5f2b62d017364215b1bcc548c422a701fb8ebbb3cfae5d7545
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.08 / 20.96 |
| Market Cap | $3.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.76 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.307 / 0.871 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0101 / 1.0770 / 0.938 |
| Primary 0.45d Spread / OI / DTE | 12.39% / 977 / 53 |
| 25d Skew Norm / 5d Delta | 0.0358 / -0.0546 |
| 25d Call Wing (Spread / OI) | 36.00% / 356.0 |
| 25d Put Wing (Spread / OI) | 16.09% / 1189.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-07 (days: 10, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 44.87% | 2.56 | 0.2945 | 15.19% | 0.1482 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $49.12 was 317% above APLD's recorded price of $11.76 (17 analysts)
- **[medium] `sentiment_price_divergence`:** APLD sentiment reads bearish (-0.30) while the share price rose 8.4% on Dec 23
- **[high] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 100th percentile of its 1-year range (1.06): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
