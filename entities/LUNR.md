---
ticker: LUNR
name: "Intuitive Machines, Inc."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -83.93
quant_composite_score: 8.04
market_cap: 2230850620.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.9
s5_sv_pct: 56.46
s5_dtc: 3.09
s5_pc_vol: 0.128
s5_em_5d_pct: 13.75
s5_div: 0.158
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 067e91f5d0b98da093d7f4b8639af558e807e3ad0df3b8fb5dc16450c0d0f969
---

# Intuitive Machines, Inc. (LUNR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.93 / 8.04 |
| Market Cap | $2.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.081 / 1.117 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8982 / 1.4708 / 0.611 |
| Primary 0.45d Spread / OI / DTE | 46.77% / 3990 / 46 |
| 25d Skew Norm / 5d Delta | 0.0696 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 2917.0 |
| 25d Put Wing (Spread / OI) | 78.69% / 644.0 |
| Risk Note |  | convexity_gate: spread 46.8% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (5.62%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | Massive $1.9B backlog and positive FCF/EBITDA create a fundamental floor. High Z-score (1.51) with improving fundamentals suggests distress is resolving, not accelerating. |
| Tribunal Summary | Despite low AltmanZ, the company reports record revenue, positive adjusted EBITDA, and $1.9B backlog. The transcript highlights successful integration of acquisitions and strong government/commercial demand, suggesting the 'distress' metrics are lagging indicators of a turnaround rather than imminent collapse. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.9 | 56.46% | 3.09 | 0.1276 | 13.75% | 0.1584 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.27 sits 142% above current price $10.00 for LUNR (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio fell to the 1st percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LUNR price up 9.4% with lower than average volume (6.54M vs 11.71M average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Intuitive Machines Stock Surges as Analysts Raise Price Targets *(sent=0.8333333333333334)*
<!-- STAGE5_END -->
