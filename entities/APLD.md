---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -60.51
quant_composite_score: 19.74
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
s5_d30: 33.23
s5_sv_pct: 34.01
s5_dtc: 2.44
s5_pc_vol: 0.378
s5_em_5d_pct: 16.49
s5_div: 0.124
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ac1adf7ae78d301c94d1899d068dde67f249c9df85e412bfb72c45f91112dfce
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.51 / 19.74 |
| Market Cap | $3.22B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.362 / 0.958 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.2307 / 1.4170 / 0.869 |
| Primary 0.45d Spread / OI / DTE | 21.74% / 3702 / 32 |
| 25d Skew Norm / 5d Delta | 0.0793 / -0.0785 |
| 25d Call Wing (Spread / OI) | 6.67% / 1360.0 |
| 25d Put Wing (Spread / OI) | 35.71% / 820.0 |
| Risk Note |  | convexity_gate: spread 21.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 23, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 33.23 | 34.01% | 2.44 | 0.3784 | 16.49% | 0.1244 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** APLD 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.71 was 394% above APLD's recorded price of $10.67 (17 analysts)
- **[medium] `options_skew_extreme`:** APLD 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
