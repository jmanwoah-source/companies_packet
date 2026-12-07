---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -49.8
quant_composite_score: 25.1
market_cap: 4381589659.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.48
s5_sv_pct: 59.5
s5_dtc: 2.33
s5_pc_vol: 1.047
s5_em_5d_pct: 14.57
s5_div: -0.068
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: e6e98b35a7c26af229174cb3b779c7f92ff28dcacb7819acbda377b909869d5f
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.80 / 25.10 |
| Market Cap | $4.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 14.49 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.386 / 0.851 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.2048 / 1.4202 / 0.848 |
| Primary 0.45d Spread / OI / DTE | 16.14% / 7909 / 39 |
| 25d Skew Norm / 5d Delta | 0.0618 / 0.0021 |
| 25d Call Wing (Spread / OI) | 9.52% / 7960.0 |
| 25d Put Wing (Spread / OI) | 6.06% / 1253.0 |
| Risk Note |  | convexity_gate: spread 16.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 30, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.95%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.48 | 59.5% | 2.33 | 1.0474 | 14.57% | -0.0682 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 100th percentile of its 1-year range (1.05): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.31 was 274% above APLD's recorded price of $14.49 (16 analysts)
- **[high] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 100th percentile of its 1-year range (1.05): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
