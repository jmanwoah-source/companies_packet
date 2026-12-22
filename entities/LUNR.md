---
ticker: LUNR
name: "Intuitive Machines, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -66.17
quant_composite_score: 16.91
market_cap: 2413780371.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.27
s5_sv_pct: 38.11
s5_dtc: 3.72
s5_pc_vol: 0.169
s5_em_5d_pct: 13.47
s5_div: 0.114
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: cd5f0734cda32bd0005c11cc9e63d3e9990637604947eeed135d1dc96165846e
---

# Intuitive Machines, Inc. (LUNR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.17 / 16.91 |
| Market Cap | $2.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.82 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.216 / 0.892 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9607 / 1.0283 / 0.934 |
| Primary 0.45d Spread / OI / DTE | 16.67% / 185 / 59 |
| 25d Skew Norm / 5d Delta | 0.0328 / -0.1784 |
| 25d Call Wing (Spread / OI) | 58.82% / 8.0 |
| 25d Put Wing (Spread / OI) | 41.71% / 189.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (5.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | Massive $1.9B backlog and positive FCF/EBITDA create a fundamental floor. High Z-score (1.51) with improving fundamentals suggests distress is resolving, not accelerating. |
| Tribunal Summary | Despite low AltmanZ, the company reports record revenue, positive adjusted EBITDA, and $1.9B backlog. The transcript highlights successful integration of acquisitions and strong government/commercial demand, suggesting the 'distress' metrics are lagging indicators of a turnaround rather than imminent collapse. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.27 | 38.11% | 3.72 | 0.1693 | 13.47% | 0.1138 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.27 was 159% above LUNR's recorded price of $9.37 (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio fell to the 3rd percentile of its 1-year range (0.17): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LUNR price up 8.7% with significantly lower volume (0 vs 8.02M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Intuitive Machines Stock Surges as Analysts Raise Price Targets *(sent=0.8333333333333334)*
<!-- STAGE5_END -->
