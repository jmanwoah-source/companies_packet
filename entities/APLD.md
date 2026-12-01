---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -82.36
quant_composite_score: 8.82
market_cap: 3928008949.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.77
s5_sv_pct: 54.25
s5_dtc: 2.33
s5_pc_vol: 0.203
s5_em_5d_pct: 15.74
s5_div: -0.11
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7f653c2ffcb9443cdaea1abb231966e8f24d8915e277d666507256ab250f2f42
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -82.36 / 8.82 |
| Market Cap | $3.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.99 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 1.117 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0449 / 1.5265 / 0.684 |
| Primary 0.45d Spread / OI / DTE | 9.16% / 1178 / 46 |
| 25d Skew Norm / 5d Delta | 0.0107 / N/A |
| 25d Call Wing (Spread / OI) | 15.95% / 544.0 |
| 25d Put Wing (Spread / OI) | 32.56% / 7105.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.35%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.77 | 54.25% | 2.33 | 0.2033 | 15.74% | -0.1103 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.31 sits 318% above current price $12.99 for APLD (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** APLD put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** APLD price up 5.7% with lower than average volume (16.12M vs 27.76M average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
