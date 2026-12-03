---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -80.66
quant_composite_score: 9.67
market_cap: 3928008949.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.94
s5_sv_pct: 46.2
s5_dtc: 2.33
s5_pc_vol: 0.518
s5_em_5d_pct: 12.78
s5_div: 0.031
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d92a00cde9d234da066e188ab882959d93ff154ca7e1ba5414f6a1f7d49d6142
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -80.66 / 9.67 |
| Market Cap | $3.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.167 / 1.117 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1477 / 1.5021 / 0.764 |
| Primary 0.45d Spread / OI / DTE | 102.49% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 198.79% / 0.0 |
| Risk Note |  | convexity_gate: spread 102.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.94 | 46.2% | 2.33 | 0.5178 | 12.78% | 0.0308 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** APLD rose 28.4% over the 5 sessions to Dec 2. Eric Luebchow at Wells Fargo raised its price target to $55 on Oct 8, 47 days before the move began. Of the 6 firms that published a price target on APLD in the 90 days before the move, 2 had revised upward, 2 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.31 sat 246% above APLD's price of $15.69 when this signal was computed (16 analysts)
- **[medium] `price_sentiment_divergence`:** APLD price up 2.6% with lower than average volume (23.26M vs 29.24M average, 0.8x), weak move that may not be sustainable

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
