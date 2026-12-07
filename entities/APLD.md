---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -67.77
quant_composite_score: 16.12
market_cap: 4381589659.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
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
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 18e7bd5ba4c575c05a03dd1a8d6bf94d57597c675af3a6dfb53086a8e2028f4b
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -67.77 / 16.12 |
| Market Cap | $4.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 14.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.283 / 0.984 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1129 / 1.4425 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 78.75% / 15 / 46 |
| 25d Skew Norm / 5d Delta | 0.1160 / 0.0563 |
| 25d Call Wing (Spread / OI) | 162.79% / 1.0 |
| 25d Put Wing (Spread / OI) | 79.65% / 0.0 |
| Risk Note |  | convexity_gate: spread 78.7%; OI 15 < 100 |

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
